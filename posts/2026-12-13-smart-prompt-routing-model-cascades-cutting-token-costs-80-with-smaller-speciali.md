# Smart Prompt Routing & Model Cascades: Cutting Token Costs 80% with Smaller Specialist Models
*Transitioning from monolithic LLM architectures to dynamic routing cascades requires treating model endpoints like a microservices tier with strict latency, confidence, and financial SLAs.*

As LLM workloads mature past prototyping, the economics of monolithic frontier models break down. Routing every inbound prompt—whether it is a complex systems-design query or a simple regex-extraction task—to a flagship model like GPT-4o or Claude 3.5 Sonnet results in massive infrastructure waste. 

This article examines the architecture of a production-grade Smart Prompt Routing and Model Cascade system. We will focus on a single concrete workload: an asynchronous document-processing pipeline extracting structured JSON from legacy invoices and technical specifications at a rate of 500 requests per second (RPS). 

---

### The Reasoning Chain: Constraints to Design

To reduce operational token costs by 80% without degrading downstream data quality, we cannot rely on static routing rules (e.g., "route user X to model Y"). We need a dynamic cascade.

```
Incoming Request -> [ Semantic Router / Classifier ]
                        |
       +----------------+----------------+
       | (Confidence > 0.85)             | (Confidence <= 0.85)
       v                                 v
[ Specialist: Llama-3-8B-Instruct ]  [ Frontier: Claude-3.5-Sonnet ]
       |                                 |
       +----------------+----------------+
                        |
                        v
               [ Output Validation ]
```

#### 1. Constraints
- **P99 Latency Budget:** End-to-end request processing must remain under 1200ms.
- **Accuracy SLA:** 99.2% schema conformance for extracted JSON.
- **Cost Ceiling:** Average cost must not exceed $0.002 per 1k tokens across the entire pipeline.

#### 2. Design
We implement a two-stage evaluation pipeline:
1. **The Fast Router:** A lightweight bi-encoder classification model or a heavily quantized 1B/3B LLM (e.g., Llama-3.2-3B-Instruct) combined with a deterministic heuristic layer. It evaluates task complexity, syntactic variance, and domain ambiguity.
2. **The Cascade Engine:** If the router's confidence score exceeds a calibrated threshold ($\tau = 0.85$), the prompt goes to a fine-tuned specialist model (e.g., Llama-3-8B-Instruct). If it falls below $\tau$, or if the specialist fails schema validation, it escalates to the frontier model.

---

### Implementation

The following Python implementation uses `asyncio` and `pydantic` to build a production-ready cascading router that intercepts requests, evaluates confidence, falls back when necessary, and validates structural output.

```python
import asyncio
import json
import logging
from typing import Any, Dict, Optional, Tuple
from pydantic import BaseModel, ValidationError

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("ModelCascadeRouter")

class InvoiceSchema(BaseModel):
    invoice_id: str
    vendor_name: str
    total_amount: float
    line_items: list[Dict[str, Any]]

class ModelClient:
    def __init__(self, name: str, cost_per_1k: float, latency_ms: int):
        self.name = name
        self.cost_per_1k = cost_per_1k
        self.latency_ms = latency_ms

    async def generate(self, prompt: str) -> str:
        await asyncio.sleep(self.latency_ms / 1000.0)
        if self.name == "specialist-8b":
            # Simulate occasional structural failure on complex documents
            if "complex_edge_case" in prompt:
                return '{"invalid_json": true'
            return json.dumps({
                "invoice_id": "INV-1002",
                "vendor_name": "Acme Corp",
                "total_amount": 150.00,
                "line_items": [{"item": "Widget", "price": 150.00}]
            })
        else:
            return json.dumps({
                "invoice_id": "INV-1002",
                "vendor_name": "Acme Corp",
                "total_amount": 150.00,
                "line_items": [{"item": "Widget", "price": 150.00}]
            })

class RouterClassifier:
    async def evaluate(self, prompt: str) -> Tuple[str, float]:
        """
        Returns a tuple of (recommended_tier, confidence_score).
        In production, this queries an embedding vector DB or a 1B classification model.
        """
        await asyncio.sleep(0.01) # 10ms classification overhead
        if len(prompt) < 200 and "complex_edge_case" not in prompt:
            return ("specialist", 0.92)
        return ("frontier", 0.61)

class CascadeEngine:
    def __init__(self):
        self.router = RouterClassifier()
        self.specialist = ModelClient("specialist-8b", cost_per_1k=0.0002, latency_ms=150)
        self.frontier = ModelClient("frontier-sonnet", cost_per_1k=0.0030, latency_ms=800)
        self.confidence_threshold = 0.85

    async def route_and_execute(self, prompt: str) -> Tuple[str, str, float]:
        tier, confidence = await self.router.evaluate(prompt)
        
        selected_model = self.specialist
        if confidence < self.confidence_threshold or tier == "frontier":
            selected_model = self.frontier
            logger.info("Routing to frontier due to confidence (%.2f) or tier directive (%s)", confidence, tier)
        else:
            logger.info("Routing to specialist with confidence (%.2f)", confidence)

        raw_output = await selected_model.generate
