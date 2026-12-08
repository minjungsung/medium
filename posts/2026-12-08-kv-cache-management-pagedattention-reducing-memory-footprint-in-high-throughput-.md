# KV Cache Management & PagedAttention: Reducing Memory Footprint in High-Throughput LLM Serving
*Unlocking 4x throughput gains under heavy concurrent transformer workloads by treating GPU memory fragmentation as an operating system paging problem.*

---

### The Problem Space and Reasoning Chain

When serving dense autoregressive Large Language Models (LLMs) like Llama-3-70B at scale, the primary system bottleneck is rarely raw compute (FLOPs). It is memory capacity and memory bandwidth. Specifically, during the generation phase, the Key-Value (KV) cache for every active request consumes a massive, dynamically growing footprint of High Bandwidth Memory (HBM).

Consider a production serving setup for an enterprise RAG pipeline:
- **Model:** Llama-3-70B (80 layers, 8 key-value heads, head dimension 128, FP16 precision).
- **Per-token KV cache size per layer:** $2 \times \text{layers} \times \text{heads} \times \text{head\_dim} \times \text{bytes\_per\_elem} = 2 \times 80 \times 8 \times 128 \times 2 = 327,680\text{ bytes} \approx 328\text{ KB/token}$.
- **Context Window:** 4,096 tokens.
- **Maximum memory per request:** $\approx 1.34\text{ GB}$ just for the KV cache.

If an A100 GPU (80GB HBM) allocates 40GB for model weights and activation scratchpads, roughly 40GB remains for the KV cache. Under static, contiguous allocation schemes—where the system pre-allocates the maximum possible context length (e.g., 4096 tokens) per request upon arrival—the maximum concurrent batch size (goodput) is capped at:

$$\frac{40\text{ GB}}{1.34\text{ GB/request}} \approx 29 \text{ concurrent requests}$$

This naive approach suffers from two fatal architectural flaws:
1. **Internal Fragmentation:** Requests rarely consume their maximum allocated context length. If an average request completes after 512 tokens, 87.5% of the pre-allocated HBM sits idle, trapped inside the reserved contiguous block.
2. **External Fragmentation:** Variable-length input prompts and output generations cause dynamic allocation and deallocation of variable-sized contiguous chunks, leading to holes in the memory space that cannot satisfy new incoming requests despite sufficient aggregate free bytes.

To break this bottleneck, we must apply operating system virtual memory principles—specifically paging—to GPU tensor allocation. This article details the implementation, failure modes, and operational trade-offs of PagedAttention for production LLM serving.

---

### Architectural Design: The Block Table and Physical KV Manager

To eliminate both internal and external fragmentation, we decouple the logical KV cache view seen by the attention layers from the physical layout in GPU memory. 

```
Logical KV Cache (Per Request):
[ Block 0 ] -> [ Block 1 ] -> [ Block 2 ]  (Contiguous to the model)

Physical HBM Blocks (Non-contiguous pool):
Block ID [14]: [ Slot 0 ... Slot 15 ]
Block ID [02]: [ Slot 0 ... Slot 15 ]
Block ID [89]: [ Slot 0 ... Slot 15 ]

Block Table (Maps Logical -> Physical):
Request A: [ 14, 02, 89 ]
```

We partition the KV cache into fixed-size physical blocks. Let each block hold KV vectors for a fixed number of tokens, $B$ (e.g., $B = 16$). 
- **Logical View:** The attention mechanism sees a contiguous sequence of tokens.
- **Physical View:** The KV cache is stored in non-contiguous physical blocks of size $B$.
- **Block Table:** A per-request lookup table that maps logical block indices to physical block IDs.

When computing FlashAttention variants over paged memory, the kernel cannot rely on standard pointer arithmetic. It must accept the block table as an input tensor and perform indirect memory lookups per token index within the CUDA kernel.

---

### Implementation: Non-Trivial Block Allocation and Custom Kernel Integration

Below is a production-grade Python implementation of a Paged Memory Manager and the corresponding PyTorch custom C++/CUDA integration hooks for managing physical block allocations and building block tables for inference engines.

```python
import torch
import torch.nn as nn
from typing import List, Dict, Tuple

class PagedKVCacheManager:
    """
    Manages physical GPU memory blocks for KV cache storage, 
    eliminating internal and external fragmentation.
    """
    def __init__(
        self,
        num_blocks: int,
        block_size: int,
        num_layers: int,
        num_kv_heads: int,
        head_dim: int,
        device: torch.device,
        dtype: torch.dtype = torch.float16
    ):
        self.num_blocks = num_blocks
        self.block_size = block_size
        self.num_layers = num_layers
        self.num_kv_heads = num_kv_heads
        self.head_dim = head_dim
        self.device = device
        self.dtype = dtype

        # Allocate the unified physical KV cache pool:
        # Shape: [num_layers, num_blocks, 2 (K and V), block_size, num_kv_heads, head_dim]
        self.kv_cache_pool = torch.empty(
            (num_layers, num_blocks, 2, block_size, num_kv_heads, head_dim),
            dtype=dtype,
            device=device
        )

        # Free block management using a simple stack-based freelist
        self.free_block_ids: List[int] = list(range(num_blocks))
        self.active_allocations: Dict[str, List[int]] = {}

    def allocate_request(self, request_id: str, initial_tokens: int) -> List[int]:
        """Allocates physical blocks for a new request based on its prompt length."""
        num_needed = (initial_tokens + self.
