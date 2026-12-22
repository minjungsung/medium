# Building Reliable LLM Agents: Why State Machines Beat Autonomous ReAct Loops
*Deterministic finite-state choreography eliminates the drift, infinite loops, and hallucinated tool arguments that plague autonomous ReAct loops in production agentic systems.*

For the past two years, the industry-standard template for LLM agents has been the Reasoning and Acting (ReAct) loop. We hand an LLM a system prompt, a scratchpad, a suite of tools, and a loose instruction to "think step-by-step until the goal is achieved." In toy applications and prompt playgrounds, this looks like magic. In production—specifically when processing multi-step financial settlements, asynchronous data migrations, or complex incident triage—unconstrained ReAct loops are a liability. They suffer from semantic drift, execute hallucinated tool arguments, and routinely enter infinite loops of unproductive self-correction.

If you are building production software where correctness, auditability, and deterministic failure domains matter, you must abandon autonomous loops. You need explicit state machine choreography where the LLM is restricted to classification, extraction, and generation within hard-coded transition boundaries.

---

### The Production Scenario: Automated Enterprise Invoice Reconciliation

To make this concrete, let us examine a single, highly specific production workload: an automated invoice reconciliation agent. 

**The Workload:** The system consumes a messy PDF invoice via email, extracts line items, queries an internal Enterprise Resource Planning (ERP) API to verify purchase orders, cross-references bank ledger entries, flags discrepancies exceeding a threshold, and either auto-approves the invoice or routes it to a human queue.

**The Failure Mode of ReAct:** An autonomous ReAct loop given these tools will frequently call the ERP API with malformed IDs, hallucinate database query parameters when an initial lookup returns empty, or get stuck in a loop trying to "re-reason" about a VAT tax code discrepancy indefinitely, burning thousands of tokens and timing out the HTTP request.

---

### Constraints & Architectural Design

When designing a production-grade agent for this workload, we must operate under strict constraints:
1. **Bounded State Space:** Every valid path from ingestion to settlement must be modeled explicitly. There is no open-ended "thinking."
2. **Idempotent Tool Execution:** Tools must be safely retryable, and state transitions must be logged transactionally.
3. **Strict Type Safety:** LLM outputs must be coerced into strongly-typed schemas (via constrained decoding/JSON mode) before any state transition evaluation occurs.
4. **Human-in-the-Loop Interrupts:** The state machine must natively support pausing execution, persisting state to disk/database, and resuming upon human authorization without losing context.

Instead of letting the LLM decide *what to do next*, we use the LLM solely as a transition guard and a data extractor at specific, well-defined nodes. The orchestrator is a deterministic state machine; the LLM is merely a stateless calculation engine plugged into specific transition edges.

---

### Implementation: State Machine Agent in Python

The following production-grade implementation uses a custom finite state machine framework combined with a structured LLM provider. It enforces strict transition rules for invoice reconciliation.

```python
import json
import logging
from enum import Enum
from typing import Any, Dict, Optional, Tuple
from pydantic import BaseModel, Field

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("InvoiceAgent")

class State(str, Enum):
    INGESTED = "INGESTED"
    EXTRACTED = "EXTRACTED"
    ERP_VERIFIED = "ERP_VERIFIED"
    DISCREPANCY_FLAGGED = "DISCREPANCY_FLAGGED"
    PENDING_HUMAN = "PENDING_HUMAN"
    APPROVED = "APPROVED"
    REJECTED = "REJECTED"
    FAILED = "FAILED"

class Event(str, Enum):
    PARSE_SUCCESS = "PARSE_SUCCESS"
    PARSE_FAILED = "PARSE_FAILED"
    VERIFY_MATCH = "VERIFY_MATCH"
    VERIFY_MISMATCH = "VERIFY_MISMATCH"
    ESCALATE = "ESCALATE"
    HUMAN_APPROVE = "HUMAN_APPROVE"
    HUMAN_REJECT = "HUMAN_REJECT"
    SYSTEM_ERROR = "SYSTEM_ERROR"

class ExtractionResult(BaseModel):
    invoice_number: str = Field(..., description="The unique invoice identifier.")
    vendor_name: str = Field(..., description="Name of the billing vendor.")
    total_amount: float = Field(..., description="Total numerical amount due.")
    po_number: Optional[str] = Field(None, description="Associated Purchase Order number.")

class DecisionResult(BaseModel):
    action: Event = Field(..., description="The next deterministic action to take based on verification.")
    reasoning: str = Field(..., description="Concise justification for the routing decision.")

class MockLLMClient:
    """Simulates a constrained-decoding LLM provider (e.g., vLLM with JSON schema enforcement)."""
    def complete_structured(self, prompt: str, schema: type[BaseModel]) -> BaseModel:
        logger.info(f"LLM Prompt received. Enforcing schema: {schema.__name__}")
        # In a real system, call an LLM API with response_format={"type": "json_object"}
        if schema == ExtractionResult:
            return ExtractionResult(
                invoice_number="INV-99887",
                vendor_name="Acme Corp",
                total_amount=15420.50,
                po_number="PO-4411"
            )
        elif schema == DecisionResult:
            return DecisionResult(
                action=Event.VERIFY_MATCH,
                reasoning="Line items match ERP purchase order totals within tolerance."
            )
        raise ValueError("Unknown schema requested")

class InvoiceStateEngine:
    def __init__(self, invoice_id: str):
        self.invoice_id = invoice_id
        self.current_state = State.INGESTED
        self.context: Dict[str, Any] = {}
        self.llm = MockLLMClient()

    def transition(self, event: Event) -> State:
        valid_transitions = {
            State.INGESTED: {Event.PARSE_SUCCESS: State.EXTRACTED, Event.
