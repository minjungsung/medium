# Semantic Caching for LLM APIs: Beyond Exact Match to Approximate Nearest Neighbors
*Replacing costly LLM calls with sub-millisecond semantic retrieval requires solving vector drift, dynamic TTLs, and cross-tenant isolation at scale.*

Exact-match string caching for Large Language Model (LLM) APIs yields cache hit rates below 12% in production multi-user systems. Users paraphrase intents, append extraneous context, or alter prompt formatting while demanding identical semantic outputs. 

We must implement a semantic caching layer that intercepts API calls, embeds the prompt, queries an Approximate Nearest Neighbor (ANN) index, and validates semantic equivalence before serving cached completions. This article details the architectural pattern, failure modes, and implementation details for a production-grade semantic cache handling 5,000 requests per second with sub-50ms tail latency.

---

### Constraints and System Assumptions

We target a multi-tenant B2B SaaS platform using Claude 3.5 Sonnet for automated code refactoring. 
* **Workload:** 5,000 RPS peak, average prompt length of 1,200 tokens, average completion length of 400 tokens.
* **Cost Profile:** Input tokens cost $3.00/M; output tokens cost $15.00/M. Uncached monthly spend exceeds $324,000.
* **Latency SLA:** P99 end-to-end latency must not exceed 800ms. The semantic cache overhead must stay under 35ms.
* **Accuracy Constraint:** A false-positive cache hit (serving a response meant for a semantically distinct prompt) results in corrupted code generation, which is a catastrophic failure mode. Precision takes precedence over recall.

---

### Architecture & Design Decisions

A naive semantic cache computes an embedding of the incoming prompt, queries a vector database for the top-1 match using cosine similarity, and returns the cached completion if the distance $\le \tau$ (where $\tau$ is a distance threshold). 

This design fails in production due to three core challenges:
1. **Curse of Dimensionality in Prompts:** High-dimensional dense embeddings (e.g., OpenAI `text-embedding-3-large` or `gte-large`) capture broad semantic topics but often conflate critical constraints. For instance, "Refactor this Python function to use asyncio" and "Refactor this Python function to use multi-threading" yield a cosine similarity of $0.91$, yet require entirely different outputs.
2. **Dynamic Context Windows & State:** System prompts change independently of user prompts. A static cache key that combines system and user prompts invalidates too aggressively.
3. **Cache Invalidation:** Codebases evolve. A cached refactoring based on an API schema from yesterday is invalid today.

#### The Dual-Stage Retrieval Pipeline

To maintain high precision without sacrificing latency, we implement a two-stage evaluation pipeline:
1. **Stage 1 (ANN Retrieval):** Filter the vector store using HNSW (Hierarchical Navigable Small World) with a strict tenant isolation namespace. Retrieve the top-$K$ ($K=5$) candidates within a strict distance threshold $\tau_{ann} \le 0.12$ (using cosine distance).
2. **Stage 2 (Cross-Encoder Re-Ranking & Guardrails):** Pass the incoming prompt and the cached prompt candidates through a lightweight cross-encoder or structural AST validator. If semantic divergence is detected, or if the underlying entity versions differ, treat it as a cache miss.

---

### Implementation

The following Python implementation uses Redis as both the vector index (via RediSearch) and the primary cache store, coupled with a local embedding client.

```python
import hashlib
import json
import logging
from typing import Any, Dict, Optional, Tuple
import numpy as np
import redis
from redis.commands.search.query import Query

logger = logging.getLogger("semantic_cache")

class ProductionSemanticCache:
    def __init__(
        self,
        redis_client: redis.Redis,
        embedding_client: Any,
        distance_threshold: float = 0.12,
        index_name: str = "llm_semantic_idx",
    ):
        self.redis = redis_client
        self.embedder = embedding_client
        self.threshold = distance_threshold
        self.index_name = index_name

    def _generate_embedding(self, text: str) -> np.ndarray:
        # Assumes embedder returns a normalized float32 numpy array of dimension 1536
        vector = self.embedder.encode(text)
        if not isinstance(vector, np.ndarray):
            vector = np.array(vector, dtype=np.float32)
        return vector / np.linalg.norm(vector)

    def _get_tenant_prefix(self, tenant_id: str) -> str:
        return f"tenant:{tenant_id}:cache"

    def get(self, tenant_id: str, system_prompt: str, user_prompt: str) -> Optional[str]:
        full_text = f"{system_prompt}\n---\n{user_prompt}"
        query_vector = self._generate_embedding(full_text)
        
        # Construct RediSearch KNN query
        # We search within the specific tenant namespace using tag indexing
        base_query = f"@tenant_id{{{tenant_id}}}=>[KNN 1 @vector $vec AS vector_score]"
        q = (
            Query(base_query)
            .return_fields("vector_score", "completion", "user_prompt_hash")
            .sort_by("vector_score")
            .dialect(2)
        )
        
        try:
            params = {"vec": query_vector.astype(np.float32).tobytes()}
            results = self.redis.ft(self.index_name).search(q, query_params=params)
            
            if not results or len(results.docs) == 0:
                return None
                
            best_match = results.docs[0]
            distance = float(best_match.vector_score)
            
            if distance > self.threshold:
                logger.info("Cache miss: distance %.4f exceeds threshold %.4f", distance, self.threshold)
                return None
                
            logger
