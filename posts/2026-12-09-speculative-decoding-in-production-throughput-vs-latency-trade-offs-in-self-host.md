# Speculative Decoding in Production: Throughput vs. Latency Trade-offs in Self-Hosted LLMs

*Achieving sub-50ms Time-to-First-Token and doubling token generation throughput on self-hosted vLLM clusters using dynamic draft models.*

---

## Introduction & Thesis

In high-throughput, latency-sensitive production environments—such as an enterprise code-generation assistant processing 2,000 concurrent requests—standard autoregressive LLM serving hits a hard memory-bandwidth ceiling. GPUs spend most of their cycles fetching weights from High Bandwidth Memory (HBM) for a single token per forward pass. 

Speculative decoding bypasses this bottleneck by pairing a massive target model (e.g., Llama-3-70B) with a lightweight draft model (e.g., Llama-3-8B). The draft model autoregressively generates $K$ candidate tokens in parallel, and the target model validates them in a single batched forward pass.

**Thesis:** Speculative decoding is not a free performance multiplier; it is an optimization lever that trades GPU compute efficiency for memory-bandwidth relief. In production, naive implementations degrade tail latency due to draft generation overhead and KV-cache fragmentation. To win, engineers must implement dynamic acceptance-rate monitoring, custom CUDA kernels for batched verification, and strict concurrency limits to prevent draft-generation thread starvation.

---

## The Production Scenario & Constraints

We evaluate a self-hosted inference cluster running on an 8x H100 SXM5 (80GB) node. 
* **Target Model:** Llama-3.1-70B-Instruct (Tensor Parallelism = 8, FP8 quantized via `vLLM`).
* **Draft Model:** Llama-3.1-8B-Instruct (Tensor Parallelism = 1, colocated on the same GPU via multi-instance orchestration, or running on an auxiliary A10G).
* **Workload:** Mixed enterprise traffic consisting of 70% short chat queries (input: 512, output: 128 tokens) and 30% long-form document generation (input: 4,096, output: 512 tokens).
* **SLAs:** P99 Time-to-First-Token (TTFT) < 100ms; P99 Inter-Token Latency (ITL) < 25ms.

```
+-----------------------------------------------------------------+
|                         vLLM Engine Node                        |
|                                                                 |
|  +--------------------+             +------------------------+  |
|  | Draft Model (8B)   | ---(K=5)--->| Target Model (70B)     |  |
|  | (TP=1, Low Latency)|             | (TP=8, Batched Verify) |  |
|  +--------------------+             +------------------------+  |
|           ^                                      |              |
|           |------- [Acceptance Feedback] --------|              |
+-----------------------------------------------------------------+
```

---

## Design & Implementation

To implement speculative decoding in a production-grade inference engine like `vLLM` or a custom C++ Triton/TensorRT-LLM wrapper, we must manage two interdependent execution loops: the draft generation phase and the target verification phase. 

Below is a production-ready Python implementation using a custom speculative execution loop that hooks into the token generation pipeline, enforcing strict memory alignment and KV-cache slot allocation.

```python
import torch
from typing import List, Tuple, Optional

class SpeculativeEngine:
    def __init__(
        self, 
        target_model: torch.nn.Module, 
        draft_model: torch.nn.Module, 
        device: torch.device,
        k_speculation: int = 5
    ):
        self.target = target_model
        self.draft = draft_model
        self.device = device
        self.k = k_speculation
        
    @torch.inference_mode()
    def draft_tokens(self, input_ids: torch.Tensor, kv_cache_draft: dict) -> Tuple[torch.Tensor, torch.Tensor]:
        """
        Autoregressively generates K draft tokens using the lightweight model.
        Returns draft_ids and their raw logits for probabilistic verification.
        """
        batch_size = input_ids.shape[0]
        current_ids = input_ids.clone()
        draft_logits = []
        
        for _ in range(self.k):
            outputs = self.draft(current_ids[:,-1:], kv_cache=kv_cache_draft)
            next_token_logits = outputs.logits[:, -1, :]
            next_token = torch.argmax(next_token_logits, dim=-1, keepdim=True)
            
            draft_logits.append(next_token_logits)
            current_ids = torch.cat([current_ids, next_token], dim=-1)
            
        generated_drafts = current_ids[:, -self.k:]
        stacked_logits = torch.stack(draft_logits, dim=1)
        return generated_drafts, stacked_logits

    @torch.inference_mode()
    def verify_and_accept(
        self, 
        prefix_ids: torch.Tensor, 
        draft_ids: torch.Tensor, 
        draft_logits: torch.Tensor,
        kv_cache_target: dict
    ) -> Tuple[torch.Tensor, int]:
        """
        Performs batched target model forward pass and applies modified rejection sampling.
        """
        full_candidate = torch.cat([prefix_ids, draft_ids], dim=-1)
        target_outputs = self.target(full_candidate, kv_cache=kv_cache_target)
        target_logits = target_outputs.logits[:, -self.k - 1:-1, :]
        
        batch_size = prefix_ids.shape[0]
        accepted_tokens = []
        num_accepted = 0
        
        # Verification loop over the K speculated tokens
        for i in range(self.k):
            target_p = torch.softmax(target_logits[:, i, :], dim=-1)
            draft_p = torch.softmax
