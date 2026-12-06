# Beyond Naive RAG: Implementing Late Chunking and Contextual Retrieval at Scale
*Moving past semantic chunking to context-aware embedding pipelines in high-throughput enterprise search.*

Building a production Retrieval-Augmented Generation (RAG) system for a multi-tenant legal and financial document repository exposes the fatal flaw of traditional chunking: context loss. When you split a 50,000-word regulatory filing into 512-token chunks, pronouns become unresolvable, local semantics override global context, and cross-reference graphs are severed. 

Naive semantic or fixed-size chunking strategies fail at scale because they operate under a false premise: that a document's internal text segments are semantically self-contained. 

To solve this for a system ingesting 2 million pages daily with a P99 retrieval latency budget of 150ms, we must abandon isolated chunking. This article details the migration from naive overlapping chunking to **Late Chunking** (preserving token-level model context before pooling) and **Contextual Retrieval** (injecting LLM-generated document-level context into individual chunks), detailing the exact architectural patterns, code implementations, and operational guardrails required for production.

---

### The Production Scenario and Constraints

Consider our target system: an internal compliance engine processing SEC filings, master services agreements, and HIPAA audits. 

*   **Workload:** 50,000 document updates daily. Average document length: 15,000 words.
*   **Latency Budget:** P99 end-to-end RAG pipeline < 800ms; Vector search and reranking phase < 120ms.
*   **Infrastructure:** Kubernetes cluster with autoscaling GPU nodes (NVIDIA L4 for embedding inference), Qdrant vector database, and an internal async ingestion pipeline built on Python, Ray, and Kafka.

Our primary constraints are memory bandwidth during batch embedding generation, API cost overhead for LLM-augmented indexing, and degradation of recall-at-k when handling deeply nested contractual cross-references.

---

### Architectural Design: Late Chunking vs. Contextual Retrieval

We evaluated two architectural patterns to address context fragmentation:

1.  **Late Chunking:** Instead of splitting text *before* embedding and losing the bidirectional attention of the transformer, we pass the *entire* long document (up to the model's maximum context window, e.g., 8k tokens) through a transformer encoder. We extract the token-level embeddings from the final hidden states, and *then* apply token-range pooling based on our structural chunk boundaries. This guarantees that the embedding of a chunk containing the word "Liability" is influenced by the definitions section three pages prior.
2.  **Contextual Retrieval:** We prepend a generated, concise context summary (derived via a cheap LLM call against the full document) to each individual chunk *before* embedding. A chunk reading *"The penalty for breach is Section 4.2"* becomes *"Context: From the 2024 Master Services Agreement between Acme Corp and Beta LLC. The penalty for breach is Section 4.2."*

In our architecture, we combine these: Late Chunking is applied to dense, continuous technical manuals where token context is paramount, while Contextual Retrieval is utilized for loosely structured multi-topic corpora where semantic drift across chunks is high.

---

### Implementation: Late Chunking Pipeline

Implementing Late Chunking requires direct access to transformer hidden states, bypassing standard `sentence-transformers` abstractions that automatically pool at the sequence level. Below is a production-grade Ray-compatible worker snippet using Hugging Face `transformers` and PyTorch.

```python
import torch
import torch.nn.functional as F
from transformers import AutoModel, AutoTokenizer
from typing import List, Dict, Any

class LateChunkingEmbedder:
    def __init__(self, model_name: str = "jinaai/jina-embeddings-v3", device: str = "cuda"):
        self.device = torch.device(device if torch.cuda.is_available() else "cpu")
        self.tokenizer = AutoTokenizer.from_pretrained(model_name, trust_remote_code=True)
        self.model = AutoModel.from_pretrained(model_name, trust_remote_code=True).to(self.device)
        self.model.eval()

    @torch.inference_mode()
    def embed_document_with_late_chunking(
        self, 
        full_document_text: str, 
        chunk_char_intervals: List[Dict[str, int]]
    ) -> List[List[float]]:
        """
        Tokenizes the full document, runs it through the transformer to get token-level
        hidden states, and applies mean-pooling over specified token spans corresponding to chunks.
        """
        inputs = self.tokenizer(
            full_document_text,
            return_tensors="pt",
            return_offsets_mapping=True,
            truncation=True,
            max_length=8192
        )
        
        offset_mapping = inputs["offset_mapping"][0].tolist()
        inputs = {k: v.to(self.device) for k, v in inputs.items() if k != "offset_mapping"}
        
        # Forward pass returning all hidden states
        outputs = self.model(**inputs)
        token_embeddings = outputs.last_hidden_state[0] # Shape: (seq_len, hidden_dim)
        
        chunk_embeddings = []
        for interval in chunk_char_intervals:
            start_char = interval["start"]
            end_char = interval["end"]
            
            # Map character intervals to token indices
            token_indices = []
            for idx, (token_start, token_end) in enumerate(offset_mapping):
                # Skip special tokens where start == end
                if token_start == token_end:
                    continue
                if token_end > start_char and token_start < end_char:
                    token_indices.append(idx)
            
            if not token_indices:
                # Fallback for empty or edge-case intervals
                span_embedding = torch.zeros(token_embeddings.shape[1], device=self.device)
            else:
                span_tokens = token_embeddings[token_indices]
                # Mean pooling
