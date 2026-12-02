# Production Vector Search at Scale: HNSW vs. IVF-PQ Trade-offs and Index Tuning
*A senior engineer's guide to navigating memory bandwidth, index build constraints, and query-time performance for high-throughput multi-tenant vector databases.*

Choosing between Hierarchical Navigable Small World (HNSW) and Inverted File with Product Quantization (IVF-PQ) is no longer a matter of running a quick benchmark on a local laptop. At scale—defined here as 100 million 1536-dimensional float32 vectors (OpenAI `text-embedding-3-large` reduced via Matryoshka or stored raw)—the choice dictates your cloud infrastructure budget, memory footprints, deployment pipeline velocity, and tail-latency SLAs. 

This article walks through the exact reasoning chain, failure modes, and tuning parameters for operating these indexes in production under a strict 15ms p99 latency SLA at 5,000 queries per second (QPS).

---

## Scenario & Constraints

We are architecting the vector retrieval layer for a global enterprise search engine. 
- **Dataset Size:** 100,000,000 vectors.
- **Dimensionality:** $d = 1536$, data type `float32` (6KB per vector raw).
- **QPS:** 5,000 read QPS, 50 write QPS (upserts/deletes).
- **SLAs:** $\le 15\text{ms}$ p99 latency, $\ge 95\%$ recall@10.
- **Hardware Budget:** Cost-optimized cloud nodes. Memory is our primary financial constraint; RAM is roughly 8x more expensive than high-throughput NVMe SSD storage per GB.

Raw uncompressed storage for 100M vectors is $100,000,000 \times 1536 \times 4\text{ bytes} \approx 614.4\text{ GB}$ of vectors alone, excluding index metadata and graph structures. 

---

## The Reasoning Chain: HNSW vs. IVF-PQ

### 1. The Memory Footprint Trap of HNSW
HNSW builds multi-layer proximity graphs. For $N = 100\text{M}$ and $d = 1536$, an HNSW index requires storing the raw vectors in RAM alongside the graph edges to compute exact distances during graph traversal.
- **RAM per vector:** $614.4\text{ GB}$ (raw data) + graph overhead ($\approx 8$ bytes per link, with $M=32$, $M_0=64$, roughly $50\text{--}100\text{ GB}$ extra). Total RAM needed: $\approx 720\text{ GB}$.
- **Node Sizing:** We would need at least 8 memory-optimized nodes (e.g., AWS `r6i.32xlarge` with 1024 GB RAM at ~$6.80/hour each), resulting in a prohibitive running cost.

### 2. The Compression Strategy of IVF-PQ
IVF-PQ tackles the memory problem by dividing the vector space into Voronoi cells via coarse quantization (IVF) and compressing the vectors using Product Quantization (PQ). 
- We split our 1536-dimensional vectors into $m = 96$ sub-vectors of dimension $d^* = 16$.
- Each sub-vector is quantized using a codebook of size $k^* = 256$ centroids (requiring 1 byte to store the centroid ID).
- Total storage per vector: $96 \times 1\text{ byte} = 96\text{ bytes}$ (plus coarse centroid metadata).
- **Compression Ratio:** $614.4\text{ GB} \to \approx 9.6\text{ GB}$ for the core vectors. 

This fits comfortably within a single node's RAM, enabling us to shift from memory-bound infrastructure to compute- and memory-bandwidth-bound infrastructure.

---

## Implementation Details

Below is a production-grade Python implementation using `faiss` demonstrating how to build, tune, and query an IVF-PQ index with residual encoding, configured to meet our constraints.

```python
import numpy as np
import faiss
import time

def create_production_ivfpq_index(
    d: int = 1536,
    nlist: int = 4096,
    m: int = 96,
    nbits: int = 8
) -> faiss.IndexIVFPQ:
    """
    Constructs an IVF-PQ index optimized for 100M 1536-dim float32 vectors.
    
    Args:
        d: Vector dimensionality.
        nlist: Number of Voronoi cells (coarse quantizer).
        m: Number of sub-quantizers (must divide d evenly: 1536 / 96 = 16).
        nbits: Bits per sub-quantizer centroid index (8 bits = 256 centroids per subspace).
    """
    assert d % m == 0, "Dimensionality must be divisible by number of sub-quantizers"
    
    # 1. Coarse Quantizer: Exact Euclidean distance search over centroids
    quantizer = faiss.IndexFlatL2(d)
    
    # 2. Main IVF-PQ Index
    # metric = METRIC_L2 (or METRIC_INNER_PRODUCT if normalized)
    index = faiss.IndexIVFPQ(quantizer, d, nlist, m, nbits)
    
    # Configure metric type explicitly
    index.metric_type = faiss.METRIC_INNER_PRODUCT
    
    return index

def train_and_populate_index(
    index: faiss.IndexIVFPQ, 
    training_data: np.ndarray, 
    base_data: np.ndarray
) -> None:
    """
    Trains the PQ codebooks and coarse quantizer, then populates the index.
    """
    print(f"Training index with {training_data.shape[0]} vectors...")
    start_time = time.time()
    
    # Training
