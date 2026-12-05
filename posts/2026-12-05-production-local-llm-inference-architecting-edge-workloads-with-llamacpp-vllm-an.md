# Production Local LLM Inference: Architecting Edge Workloads with llama.cpp, vLLM, and Ollama
*Choosing the right inference engine for sub-50ms embedded and air-gapped edge deployments requires evaluating memory fragmentation, NUMA topology, and hardware quantization overheads rather than generic benchmark throughput.*

---

## The Production Scenario & Constraints

We are architecting the inference subsystem for an industrial IoT edge gateway deployed in air-gapped manufacturing plants. The hardware target is a standardized ruggedized industrial PC: an AMD Ryzen Embedded 8845HS (8 Cores, 16 Threads, AMD Radeon 780M iGPU via ROCm) with 64GB of unified LPDDR5x RAM operating at 6400MT/s. 

Our application workload requires running a fine-tuned 8-billion parameter model (Llama-3-8B-Instruct, quantized to GGUF Q4_K_M) alongside a zero-shot classification model. 

### Operational Constraints
1. **Air-Gapped Infrastructure:** Zero external network access. All model weights, runtimes, and dependencies must be packaged in a deterministic container image.
2. **Thermal & Power Envelope:** Sustained power draw must not exceed 45W to prevent thermal throttling of the passive chassis.
3. **Latency SLA:** Time to First Token (TTFT) must be under 150ms for a 512-token prompt; inter-token generation latency (ITL) must maintain a strict P99 of $< 25$ms to drive real-time telemetry anomaly parsing.
4. **Memory Footprint:** The entire system container, including the OS runtime and auxiliary services, cannot exceed 50GB of RAM allocation, leaving a hard ceiling of 14GB for LLM inference overhead (context caches, weights, and KV caches).

---

## Engine Evaluation & Design Reasoning

To satisfy these constraints, we evaluate three prominent runtimes: **vLLM**, **Ollama**, and **llama.cpp** (via its native C++ API and Python bindings).

```
+-----------------------------------------------------------------+
|                       Edge Gateway Host                         |
|  +-----------------------------------------------------------+  |
|  |                    Container Runtime                      |  |
|  |  +--------------------+  +-----------------------------+  |  |
|  |  |     vLLM (ROCm)    |  |     llama.cpp (Backend)     |  |  |
|  |  | (CUDA/ROCm PyTorch)|  | (Pure C/C++, BLAS, Vulkan)  |  |  |
|  |  +--------------------+  +-----------------------------+  |  |
|  |  +--------------------------------------------------+  |  |  |
|  |  |                   Ollama Server                  |  |  |  |
|  |  +--------------------------------------------------+  |  |  |
|  +-----------------------------------------------------------+  |
+-----------------------------------------------------------------+
```

### vLLM
* **Architecture:** Python-centric framework leveraging PyTorch, optimized for server-grade discrete GPUs via PagedAttention.
* **Edge Fit:** Poor. vLLM's memory management relies heavily on CUDA/ROCm memory allocators that expect discrete VRAM pools. On unified memory architectures (like AMD APUs or Apple Silicon), vLLM struggles with Host-to-Device memory mapping efficiency. Its startup overhead involves PyTorch JIT compilation checks and heavy initialization paths that consume excessive RAM and introduce a 10–15 second cold-start penalty.

### Ollama
* **Architecture:** Go wrapper around a modified `llama.cpp` backend, exposing a clean REST/JSON API.
* **Edge Fit:** Moderate. Ollama abstracts away runtime flags, making containerization trivial. However, its abstraction layer hides fine-grained thread allocation, NUMA node binding, and exact KV-cache quantization configurations. For production edge deployments requiring deterministic CPU/GPU core pinning and memory locking (`mlock`), Ollama's auto-tuning heuristics can lead to unpredictable latency spikes under heavy containerized resource contention.

### llama.cpp
* **Architecture:** Pure C/C++ implementation with zero external runtime dependencies, supporting multiple backends (CUDA, ROCm, Vulkan, Metal, CPU BLAS).
* **Edge Fit:** Excellent. `llama.cpp` operates directly on raw memory pointers, supports exact GGUF quantization formats down to 2 bits, and exposes low-level control over KV cache data types (`f16`, `q8_0`, `q4_0`). Its memory footprint is deterministic, and it initializes in under 200 milliseconds.

**Decision:** We select **llama.cpp** embedded directly via its C++ library or via a zero-overhead Python C-extension binding. We reject vLLM due to unified memory allocation inefficiencies and Ollama due to a lack of deterministic process/thread pinning control.

---

## Implementation: Production llama.cpp Wrapper

To integrate `llama.cpp` into our edge daemon safely, we implement a robust C++ wrapper that manages model loading, thread affinity, and context allocation without leaking memory or violating our 45W thermal envelope by pegging all 16 hardware threads unnecessarily.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <stdexcept>
#include "llama.h"

class LlamaInferenceEngine {
private:
    llama_model* model_;
    llama_context* ctx_;
    llama_sampler* sparams_;
    int32_t n_ctx_;

public:
    LlamaInferenceEngine(const std::string& model_path, int32_t n_ctx, int32_t n_threads) {
        llama_backend_init();

        llama_model_params model_params = llama_model_default_params();
        model_params.use_mlock = true; // Prevent swapping to disk on edge devices
        
        model_ = llama_model_load_from_file(model_path.c_str(), model_params);
        if (!model_) {
            throw std::runtime_error("Failed to load model from: " + model_path);
        }

        llama_context_params ctx_params = llama_context_default_params();
        ctx_params.n
