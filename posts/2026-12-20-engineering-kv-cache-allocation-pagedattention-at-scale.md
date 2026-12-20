# Engineering KV Cache Allocation: PagedAttention at Scale
*Moving from contiguous allocation to virtual memory paging in high-throughput LLM serving eliminates internal fragmentation and unlocks 4x higher concurrent request capacity.*

---

### The Constraints: KV Cache Memory Wall

In high-throughput LLM serving systems, memory bandwidth and capacity are the ultimate bottlenecks. Consider a production deployment of Llama-3-70B serving a sustained workload of 500 concurrent requests, each averaging 2,000 input tokens and 500 output tokens. 

Using FP16 precision, the Key-Value (KV) cache footprint for a single token per layer across 80 layers is calculated as:
$$\text{Bytes per token} = 2 \text{ (Key and Value)} \times \text{num\_layers} \times \text{num\_heads} \times \text{head\_dim} \times \text{bytes\_per_element}$$
For Llama-3-70B, this is $2 \times 80 \times 64 \times 128 \times 2 = 2.62 \text{ MB per token}$. 

For a context length of 2,500 tokens, a single request consumes $6.55 \text{ GB}$ of dedicated KV cache. Across 500 concurrent requests, the system demands $3.27 \text{ TB}$ of GPU memory just for the KV cache—far exceeding the physical VRAM available in an 8-way H100 node ($640 \text{ GB}$).

Traditionally, systems allocated a contiguous memory block per request sized for the maximum possible sequence length (e.g., 4,096 or 8,192 tokens) upfront to avoid out-of-memory errors during generation. This approach suffers from two severe inefficiencies:
1. **Internal Fragmentation:** Requests rarely reach the maximum sequence length. Pre-allocating for 8k tokens when the average length is 2.5k wastes over 68% of the allocated memory.
2. **External Fragmentation:** Dynamic arrivals and departures of variable-length sequences leave non-contiguous free memory chunks that cannot be reclaimed by neighboring allocations.

To break this memory wall, we must manage the KV cache like an operating system manages virtual memory: via paging.

---

### Design: Operating System Principles Applied to Transformers

PagedAttention partitions the KV cache of each sequence into fixed-size *blocks* (analogous to virtual memory pages), where each block holds the KV vectors for a fixed number of tokens (e.g., 16 tokens per block). 

Instead of requiring a contiguous chunk of physical GPU memory, a sequence's KV cache is represented by a *logical-to-physical block table*. When the model generates a new token, the attention kernel indexes into the block table to resolve the physical memory addresses of past key and value vectors.

```
Logical Blocks (Sequence 1):  [Block 0] ---> [Block 1] ---> [Block 2]
                                   |              |              |
Physical Block Table:              v              v              v
Pool of Physical Blocks:      [Block #14]    [Block #3]     [Block #88]
```

This architecture decouples logical continuity from physical placement. 
- **Memory Waste Reduction:** Memory is allocated lazily on a per-block basis as tokens are generated. Internal fragmentation is bounded to the size of a single block (at most 16 tokens of waste).
- **Block Sharing (Prefix Caching):** Multiple sequences sharing a common system prompt or prefix can point to the exact same physical blocks in memory, eliminating redundant computation and storage.

---

### Implementation: Custom CUDA Paged Attention Kernel

Below is a production-grade PyTorch custom C++/CUDA extension pattern implementing the core pointer-arithmetic and block-lookup logic required for PagedAttention execution within the attention forward pass.

```cpp
#torch_bind.h
#include <torch/extension.h>

// Computes attention scores using a paged physical block table for the KV cache.
torch::paged_attention_forward(
    torch::Tensor& query,          // [num_seqs, num_heads, head_size]
    torch::Tensor& key_cache,      // [num_blocks, num_kv_heads, head_size, block_size]
    torch::Tensor& value_cache,    // [num_blocks, num_kv_heads, head_size, block_size]
    torch::Tensor& block_tables,   // [num_seqs, max_num_blocks_per_seq]
    torch::Tensor& context_lens,   // [num_seqs]
    int max_context_len,
    float scale
);
```

```cuda
// paged_attention_kernel.cu
#include <torch/extension.h>
#include <cuda_runtime.h>
#include <cuda_fp16.h>

template <typename scalar_t>
__global__ void paged_attention_kernel(
    const scalar_t* __restrict__ q,          // [num_seqs, num_heads, head_size]
    const scalar_t* __restrict__ k_cache,    // [num_blocks, num_kv_heads, head_size, block_size]
    const scalar_t* __restrict__ v_cache,    // [num_blocks, num_kv_heads, head_size, block_size]
    const int* __restrict__ block_tables,    // [num_seqs, max_num_blocks_per_seq]
    const int* __restrict__ context_lens,    // [num_seqs]
    scalar_t* __restrict__ out,              // [num_seqs, num_heads, head_size]
    const float scale,
    const int num_heads,
    const int num_kv_heads,
    const int head_size,
    const int block_size,
    const int max_num_blocks_per_seq
) {
    // Thread identification
    const int token_idx = blockIdx.x; // Corresponds to sequence index
    const int head_idx = threadIdx.x; // Corresponds to attention head
    
    if (token_idx >= gridDim.x || head_idx
