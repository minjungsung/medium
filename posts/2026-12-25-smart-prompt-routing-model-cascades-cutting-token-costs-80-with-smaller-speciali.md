# Smart Prompt Routing & Model Cascades: Cutting Token Costs 80% with Smaller Specialist Models
*Architecting a production-grade inference proxy that offloads 80% of enterprise support queries from frontier LLMs to fine-tuned local models without degrading semantic accuracy.*

Most enterprise LLM deployments suffer from a severe architectural anti-pattern: treating the Large Language Model inference endpoint as a monolithic, one-size-fits-all API. Routing a simple password-reset query or a basic syntax-checking request to a 400-billion-parameter frontier model like GPT-4o or Claude 3.5 Sonnet is an egregious waste of capital and compute. 

To achieve sustainable unit economics at scale, you must implement **Smart Prompt Routing and Model Cascades**. This is not a naive keyword-matching heuristic; it is an intelligent, multi-stage inference pipeline that classifies semantic intent, evaluates prompt complexity, and cascades requests through a hierarchy of models—from local, quantized specialist models up to frontier APIs only when confidence thresholds fail.

---

### The Production Scenario & Constraints

Consider an enterprise customer support platform processing 5 million user interactions per month. 

*   **Workload Characteristics:** 65% are deterministic transactional queries (order status, returns, standard policy lookups); 20% require moderate contextual reasoning (multi-step troubleshooting, account configuration); 15% demand deep synthesis, creative resolution, or nuanced policy interpretation.
*   **Latency SLA:** p95 < 800ms for the entire response lifecycle.
*   **Cost Target:** Reduce baseline inference spend from $0.03/1k tokens blended average down to < $0.006/1k tokens.
*   **Accuracy Constraint:** Zero tolerance for hallucinated account policies; fallback to human agents must occur gracefully if confidence drops.

---

### Reasoning Chain: From Constraints to Design

1.  **Constraint Analysis:** A flat API call to a frontier model for every request blows the budget. However, routing everything to a local 8B parameter model (e.g., Llama-3-8B-Instruct) causes accuracy to plummet on the 15% complex tail, driving up human-escalation rates.
2.  **The Cascade Hypothesis:** We can combine a lightweight embedding-based router, a fast classification head, and a model cascade to route requests dynamically. 
3.  **The Routing Strategy:** 
    *   **Tier 0 (Deterministic):** Regex/Exact Match (Cost: $0, Latency: <1ms).
    *   **Tier 1 (Local Specialist):** Llama-3-8B-Instruct hosted on vLLM with Tensor Parallelism (Cost: ~$0.0002/1k tokens, Latency: ~120ms). Handles Tiers 0 and 1 semantic intent.
    *   **Tier 2 (Frontier Fallback):** Claude 3.5 Sonnet or GPT-4o, invoked *only* when Tier 1 outputs low semantic confidence or signals an unresolvable out-of-distribution state.

---

### Architecture & Implementation

The following Python implementation demonstrates a production-grade async prompt router and cascade engine. It uses FastAPI, an async HTTP client for model endpoints, and a deterministic fallback structure.

```python
import asyncio
import logging
import time
from enum import Enum
from typing import Any, Dict, List, Optional
import httpx
from pydantic import BaseModel, Field

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("PromptRouter")

class ModelTier(str, Enum):
    CACHE = "cache"
    LOCAL_SPECIALIST = "local-llama-8b"
    FRONTIER = "frontier-claude-3-5"

class InferenceRequest(BaseModel):
    user_id: str
    prompt: str
    max_tokens: int = Field(default=500, ge=1, le=2048)
    temperature: float = Field(default=0.1, ge=0.0, le=1.0)

class InferenceResponse(BaseModel):
    content: str
    tier_used: ModelTier
    latency_ms: float
    token_count: int

class PromptRouterEngine:
    def __init__(self, local_url: str, frontier_client: httpx.AsyncClient, confidence_threshold: float = 0.85):
        self.local_url = local_url
        self.frontier_client = frontier_client
        self.confidence_threshold = confidence_threshold
        # Pre-compile structural regex or load lightweight intent classifiers here

    async def _query_local_model(self, request: InferenceRequest) -> Dict[str, Any]:
        payload = {
            "model": "meta-llama/Meta-Llama-3-8B-Instruct",
            "messages": [{"role": "user", "content": request.prompt}],
            "max_tokens": request.max_tokens,
            "temperature": request.temperature,
            "logprobs": True,
            "top_logprobs": 1
        }
        async with httpx.AsyncClient(timeout=5.0) as client:
            response = await client.post(f"{self.local_url}/v1/chat/completions", json=payload)
            response.raise_for_status()
            return response.json()

    def _calculate_confidence(self, local_response: Dict[str, Any]) -> float:
        """
        Derive a proxy confidence score from token logprobs returned by the local model.
        Lower negative logprobs indicate higher model certainty.
        """
        try:
            choices = local_response.get("choices", [])
            if not choices:
                return 0.0
            
            logprobs = choices[0].get("logprobs", {}).get("content", [])
            if not logprobs:
                return 0.5 # Default middle ground if logprobs are stripped

            # Average the exponential of logprobs to get pseudo-probabilities
            import math
            prob_sum = sum(math.exp(lp.get("logprob", -5.0)) for lp in logprobs)
            avg_confidence = prob_sum / len(logprobs)
            return min(max(avg_confidence,
