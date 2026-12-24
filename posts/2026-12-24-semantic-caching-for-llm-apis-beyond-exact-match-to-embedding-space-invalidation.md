# Semantic Caching for LLM APIs: Beyond Exact Match to Embedding-Space Invalidation
*Bridging vector similarity search and distributed cache invalidation to slash LLM infrastructure spend without polluting downstream context.*

---

### The Constraints and the Cost Profile

We operate a high-throughput multi-tenant SaaS application that routes roughly 4.2 million user prompts daily to `gpt-4o`. Our baseline P99 latency sits at 1,450ms, and our monthly API expenditure hovers at $68,000. 

Traditional exact-match caching (Redis keys built via SHA-256 hashes of the raw prompt string) yields a paltry 4.3% hit rate. Users phrase functionally identical intents differently: *"Summarize this code in 3 bullet points"* vs *"Give me a concise 3-item breakdown of this snippet."* 

To drive down costs and latency, we need semantic caching: matching incoming prompts against previously embedded queries using vector similarity. However, naive semantic caching introduces a catastrophic failure mode: returning stale answers when underlying domain entities update, or worse, cross-tenant data leaks. 

This article walks through the production-grade design, implementation, and operational hardening of a semantic caching proxy that handles sub-15ms vector lookup, tenant isolation, and cryptographic invalidation.

---

### System Design: The Architecture of a Semantic Cache

A production semantic cache is not merely a vector database sitting in front of an LLM. It requires a four-tier pipeline executed synchronously on the hot path:

1. **Deterministic Normalization & Tenant Partitioning**: Strip whitespace, normalize casing, and prepend strict tenant context namespaces to prevent cross-tenant vector contamination.
2. **Local Embedding Generation**: Generate a low-dimensional embedding (e.g., `text-embedding-3-small`, 1536 dims, or quantized to 512 via Matryoshka representations) with an aggressive local timeout ($<25$ms).
3. **Approximate Nearest Neighbor (ANN) Lookups with Metadata Filtering**: Query a vector store (e.g., pgvector with HNSW) enforcing tenant boundaries and entity-version checks.
4. **Distance Thresholding & TTL/Invalidation Verification**: Reject matches where cosine distance exceeds an empirically tuned threshold (typically $\le 0.08$), and verify that the underlying entity hash matches the current database state.

```
[Client Request] 
       │
       ▼
[1. Normalizer & Tenant Namespace]
       │
       ▼
[2. Embedder (Local/Fast)] ──(Cache Miss)──> [Forward to LLM API]
       │                                            │
       ├─(Cache Hit)                                ▼
       │                                     [Store in Postgres/pgvector]
       ▼                                            │
[Return Cached Response] <──────────────────────────┘
```

---

### Implementation: The Core Pipeline

Below is a production-ready Python implementation using `asyncpg`, `pgvector`, and a local embedding client. It enforces tenant isolation at the SQL level and verifies semantic distance via cosine distance operators (`<=>`).

```python
import asyncio
import hashlib
import os
from typing import Optional, Tuple
import asyncpg
import numpy as np

class SemanticCache:
    def __init__(self, pool: asyncpg.Pool, similarity_threshold: float = 0.08):
        self.pool = pool
        self.threshold = similarity_threshold  # Cosine distance: 0 is identical

    async def _get_embedding(self, text: str) -> list[float]:
        # Assume an internal low-latency microservice or local ONNX runtime
        # Returning a normalized 1536-dimensional vector for demonstration
        await asyncio.sleep(0.01) # Simulated network latency
        vec = np.random.randn(1536).astype(np.float32)
        return (vec / np.linalg.norm(vec)).tolist()

    def _hash_entities(self, entity_ids: list[str]) -> str:
        # Create a deterministic hash of current database entity versions
        hasher = hashlib.sha256()
        for eid in sorted(entity_ids):
            hasher.update(eid.encode("utf-8"))
        return hasher.hexdigest()

    async def get(
        self, tenant_id: str, prompt: str, entity_versions: list[str]
    ) -> Optional[str]:
        embedding = await self._get_embedding(prompt)
        current_entity_hash = self._hash_entities(entity_versions)
        embedding_str = "[" + ",".join(map(str, embedding)) + "]"

        query = """
            SELECT response, (embedding <=> $1::vector) as distance
            FROM semantic_cache
            WHERE tenant_id = $2
              AND entity_hash = $3
              AND (embedding <=> $1::vector) <= $4
            ORDER BY distance ASC
            LIMIT 1;
        """

        async with self.pool.acquire() as conn:
            row = await conn.fetchrow(
                query, embedding_str, tenant_id, current_entity_hash, self.threshold
            )
            if row:
                return row["response"]
        return None

    async def set(
        self,
        tenant_id: str,
        prompt: str,
        response: str,
        entity_versions: list[str],
    ) -> None:
        embedding = await self._get_embedding(prompt)
        current_entity_hash = self._hash_entities(entity_versions)
        embedding_str = "[" + ",".join(map(str, embedding)) + "]"

        query = """
            INSERT INTO semantic_cache (tenant_id, prompt, response, embedding, entity_hash, created_at)
            VALUES ($1, $2, $3, $4::vector, $5, NOW())
            ON CONFLICT (tenant_id, prompt) 
            DO UPDATE SET 
                response = EXCLUDED.response,
                embedding = EXCLUDED.embedding,
                entity_hash = EXCLUDED.entity_hash,
                created_at = NOW();
        """

        async with self.pool.acquire() as conn:
            await conn.execute(
                query, tenant_id,
