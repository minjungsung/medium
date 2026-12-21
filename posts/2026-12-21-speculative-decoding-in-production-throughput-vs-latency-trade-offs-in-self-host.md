# Speculative Decoding in Production: Throughput vs. Latency Trade-offs in Self-Hosted LLMs
*A systems-level guide to deploying draft-target speculative decoding in self-hosted vLLM environments, maximizing time-to-first-token (TTFT) and token-per-second (TPS) without memory fragmentation.*

---

### The Production Scenario
We operate a self-hosted LLM inference cluster running a 70B parameter target model (e.g., Llama-3-70B-Instruct) quantized to FP8, paired with a 1B parameter draft model (e.g., Llama-3-8B-Instruct or a custom distilled 1.5B model) on a single node of 8x NVIDIA H100 80GB SXM5 GPUs using Tensor Parallelism ($TP=8$). Our workload is mixed: high-concurrency API traffic (chat) interleaved with batch code-generation tasks. 

Our core constraint: Memory bandwidth saturation limits token generation to ~18 tokens/sec per GPU stream during auto-regressive decoding, while compute capacity ($PFLOPS$) sits idle waiting for memory fetches. Speculative decoding promises to hide this memory latency by letting the small draft model generate $K$ candidate tokens in parallel passes, which the large target model then verifies in a single forward pass.

However, naive implementations destroy GPU cache efficiency, trigger OOMs via KV-cache fragmentation during variable sequence lengths, and cause tail latency ($p_{99}$) spikes when the draft acceptance rate drops below critical thresholds. 

---

### Constraints & Reasoning Chain

1. **Memory Ceiling ($TP=8$ KV Cache Allocation):**
   A 70B FP8 model requires ~70GB for weights. 8x H100s provide 640GB VRAM. After weights, activations, and CUDA graphs, we have ~320GB left for the vLLM PagedAttention KV cache. Introducing a draft model consumes additional static VRAM (~2GB for 1B weights) and requires a synchronized secondary KV cache allocation pool.
2. **Draft-Target Divergence Penalties:**
   If the draft model's vocabulary or tokenization drifts from the target model, the verification pass fails catastrophically, forcing token rollbacks and wasting compute cycles.
3. **Batch Scheduling Asymmetry:**
   vLLM schedules requests in dynamic batches. Speculative decoding requires batch-level alignment: every sequence in the iteration step must either participate in speculation or fall back to standard decoding, lest the tensor shapes during the verification multi-token pass cause out-of-bounds kernel launches.

---

### Implementation: Configuring and Tuning vLLM Speculative Decoding

We configure vLLM via its Python engine API, implementing draft-target verification with a lookahead window $K=5$.

```python
from vllm import AsyncEngineArgs, AsyncLLMEngine, SamplingParams
import uvicorn
from fastapi import FastAPI, HTTPException
pydantic_settings = None # Assumed imported

app = FastAPI()

# System configuration for self-hosted H100 cluster
engine_args = AsyncEngineArgs(
    model="meta-llama/Llama-3-70b-Instruct-FP8",
    speculative_model="meta-llama/Llama-3-8b-Instruct",
    num_speculative_tokens=5,
    speculative_draft_tensor_parallel_size=1, # Draft model fits on single GPU or runs replicated
    tensor_parallel_size=8,
    gpu_memory_utilization=0.90,
    max_model_len=4096,
    enforce_eager=False, # Enable CUDA graphs for target verification pass
    kv_cache_dtype="fp8", # Crucial for freeing VRAM for draft KV cache
)

engine = AsyncLLMEngine.from_engine_args(engine_args)

@app.post("/v1/generate")
async def generate_text(prompt: str, max_tokens: int = 512):
    sampling_params = SamplingParams(
        temperature=0.0, # Speculative decoding efficiency drops at high temperature due to lower acceptance rates
        max_tokens=max_tokens
    )
    request_id = f"req-{id(prompt)}"
    
    results_generator = engine.generate(prompt, sampling_params, request_id)
    final_output = None
    async for request_output in results_generator:
        final_output = request_output
        
    return {
        "text": final_output.outputs[0].text,
        "metrics": {
            "prompt_tokens": len(final_output.prompt_token_ids),
            "output_tokens": len(final_output.outputs[0].token_ids),
            "spec_acceptance_rate": getattr(final_output, "spec_metrics", {}).get("acceptance_rate", 0.0)
        }
    }

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### Custom Draft Verification Interceptor

To prevent tail-latency degradation when the draft model generates out-of-distribution tokens, we implement a dynamic rollback hook that disables speculation when the rolling acceptance rate drops below 40% over a sliding window of 100 requests.

```python
import time
from collections import deque
from typing import List

class AdaptiveSpeculationController:
    def __init__(self, window_size: int = 100, threshold: float = 0.40):
        self.acceptance_history = deque(maxlen=window_size)
        self.threshold = threshold
        self.speculation_active = True
        self.last_evaluation = time.time()

    def record_batch(self, accepted_tokens: int, proposed_tokens: int) -> None:
        if proposed_tokens == 0:
            rate = 0.0
        else:
            rate = accepted_tokens / proposed_tokens
        self.acceptance_history.append(rate)
        self.evaluate_state()

    def evaluate_state(self) -> None:
        if len(self.acceptance_history) < self.acceptance_history.
