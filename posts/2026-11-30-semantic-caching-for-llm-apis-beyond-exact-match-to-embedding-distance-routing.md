# Semantic Caching for LLM APIs: Beyond Exact Match to Embedding-Distance Routing
*Moving past deterministic key-value lookups to state-aware, threshold-bounded semantic caching that survives prompt drift.*

Deterministic caching fails at scale for LLM applications. When users phrase identical intents with minor syntactic variations, exact-match Redis keys register cache misses, triggering expensive, redundant downstream round-trips to frontier inference endpoints. 

Semantic caching intercepts incoming requests, computes vector embeddings, and searches a low-latency vector store for historical prompts within a strict mathematical distance threshold. If found, it bypasses inference and returns the cached completion. 

However, naive semantic caching introduces silent data corruption: returning a semantically close completion that violates contextual constraints, user permissions, or freshness requirements. To run semantic caching in production for a high-throughput, multi-tenant RAG (Retrieval-Augmented Generation) assistant, we must solve embedding drift, dynamic invalidation, and index fragmentation.

---

### Constraints, System Architecture, and Design Decisions

We examine a production workload: an enterprise compliance chatbot handling 1,200 requests per minute (RPM) backed by GPT-4o. The system operates under three hard constraints:
1. **Latency budget:** Cache lookup overhead must add less than 15ms at the p99.
2. **Accuracy boundary:** A false positive (returning a semantically similar but factually distinct compliance answer) results in a critical regulatory breach.
3. **Multi-tenancy:** Data isolation is strict; tenant A's cached completions must never bleed into tenant B's context, even if the prompt phrasing is identical.

#### The Design Chain
- **Storage Tier:** We separate the vector index from the payload store. We use a dedicated in-memory vector index (Fauss/HNSW via Redis or pgvector) for the cosine distance lookup, and a relational document store for the actual completion payloads, metadata, and invalidation tokens.
- **Embedding Model:** We use a lightweight, dedicated embedding model (`text-embedding-3-small`) rather than relying on the inference model to generate query vectors, balancing embedding latency (~8ms) against semantic fidelity.
- **Distance Metric & Thresholding:** We enforce Cosine Distance with a strict ceiling of $d \le 0.05$. Because prompt semantics are non-linear, Euclidean distance degrades in high-dimensional spaces; cosine distance isolates the directional vector of intent, ignoring minor token length variances.

---

### Implementation: The Semantic Cache Proxy

The following Python implementation demonstrates a production-grade async semantic cache proxy layer using `pgvector` for vector similarity and async Redis for cache metadata handling.

```python
import asyncio
import hashlib
import json
from typing import Any, Dict, Optional, Tuple
import asyncpg
import openai
from redis.asyncio import Redis

class SemanticCache:
    def __init__(self, pg_pool: asyncpg.Pool, redis_client: Redis, openai_client: openai.AsyncOpenAI):
        self.pg_pool = pg_pool
        self.redis = redis_client
        self.openai = openai_client
        self.embedding_model = "text-embedding-3-small"
        self.distance_threshold = 0.05  # Strict cosine distance ceiling

    async def _get_embedding(self, text: str) -> list[float]:
        response = await self.openai.embeddings.create(
            input=[text],
            model=self.embedding_model
        )
        return response.data[0].embedding

    async def get(self, tenant_id: str, prompt: str) -> Optional[str]:
        # 1. Generate query embedding
        query_vector = await self._get_embedding(prompt)
        vector_str = "[" + ",".join(map(str, query_vector)) + "]"

        # 2. Execute bounded vector search with tenant isolation and TTL check
        query = """
            SELECT completion, (embedding <=> $1::vector) as distance
            FROM semantic_cache
            WHERE tenant_id = $2
              AND expires_at > NOW()
            ORDER BY embedding <=> $1::vector ASC
            LIMIT 1;
        """
        
        async with self.pg_pool.acquire() as conn:
            row = await conn.fetchrow(query, vector_str, tenant_id)

        if not row:
            return None

        # 3. Validate against strict distance threshold
        if row["distance"] > self.distance_threshold:
            return None

        return row["completion"]

    async def set(self, tenant_id: str, prompt: str, completion: str, ttl_seconds: int = 3600) -> None:
        query_vector = await self._get_embedding(prompt)
        vector_str = "[" + ",".join(map(str, query_vector)) + "]"
        prompt_hash = hashlib.sha256(prompt.encode("utf-8")).hexdigest()

        upsert_query = """
            INSERT INTO semantic_cache (tenant_id, prompt_hash, embedding, completion, expires_at)
            VALUES ($1, $2, $3::vector, $4, NOW() + make_interval(secs := $5))
            ON CONFLICT (tenant_id, prompt_hash) 
            DO UPDATE SET 
                embedding = EXCLUDED.embedding,
                completion = EXCLUDED.completion,
                expires_at = EXCLUDED.expires_at;
        """

        async with self.pg_pool.acquire() as conn:
            await conn.execute(
                upsert_query, 
                tenant_id, 
                prompt_hash, 
                vector_str, 
                completion, 
                ttl_seconds
            )
```

To back this implementation, the PostgreSQL schema requires an HNSW index configured for inner product or cosine distance to guarantee sub-millisecond nearest-neighbor retrieval at scale.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE semantic_cache (
    id BIGSERIAL PRIMARY KEY,
    tenant_id VARCHAR(64) NOT NULL,
    prompt_hash VARCHAR(64) NOT NULL,
    embedding vector(1536) NOT NULL,
    completion TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    expires
