# Structured Outputs in Production: Eliminating Schema Drift with Pydantic, Instructor, and BAML
*Bridging the gap between probabilistic LLMs and deterministic business logic requires shifting schema enforcement from post-hoc parsing to compile-time guarantees.*

For a decade, senior engineers have treated software inputs as deterministic contracts: JSON schemas, protobufs, and SQL DDLs. Large Language Models break this invariant. They emit token distributions, not structured objects. When we ask an LLM to "extract invoice items," we are inviting schema drift—where field names mutate, types coerce unexpectedly, and nested arrays vanish halfway through generation. 

Post-hoc JSON parsing with `try/except` blocks is a naive mitigation that merely defers failure to downstream consumers. If you run mission-critical pipelines—such as parsing unstructured vendor invoices into an ERP system—relying on prompt engineering and hope is a resume-generating event.

To achieve production-grade determinism, we must constrain the model's decoding trajectory or intercept token generation at the transport layer. This article explores how to eliminate schema drift by moving from standard API calls to strict, typed generation pipelines using Pydantic, Instructor, and BAML.

## The Production Scenario: Automated Invoice Ingestion

We will examine a single high-throughput workload: extracting structured invoice data from multi-page PDF text dumps. 
- **Input:** 5,000 raw text strings per hour extracted from heterogeneous supplier invoices.
- **Output:** A validated, strongly typed `Invoice` domain model ready for double-entry bookkeeping insertion.
- **Constraints:** Zero tolerance for type coercion failures (e.g., strings in numeric amount fields), mandatory line-item tax calculations, and strict P3 latency bounds under 2,500ms per document.

We assume access to an OpenAI-compatible or local inference engine supporting constrained decoding (such as vLLM with `guided_decoding`).

---

## The Evolution of Schema Enforcement

Let us trace the implementation path from raw API calls to robust, domain-safe generation, evaluating three paradigms.

### 1. Pydantic-Only (The Native Approach)
Using OpenAI's native `response_format={"type": "json_object"}` combined with a Pydantic validator guarantees valid JSON, but provides zero schema guarantee during token generation. The model can still return an empty object or omit required keys, forcing runtime validation exceptions.

### 2. Instructor (The Middleware Pattern)
Instructor wraps standard HTTP clients (like OpenAI or Anthropic), patching the API payload with JSON schemas derived from Pydantic models. It leverages function calling or constrained JSON modes, automatically retrying malformed outputs up to $N$ times using the raw validation error as corrective feedback in the next prompt turn.

### 3. BAML (The Domain-Specific Language Approach)
BAML (Boundary AI Modeling Language) decouples your prompt and schema definitions from application code entirely. It compiles into native Python (or TypeScript/Rust) client code, optimizes token generation via native engine integrations, and enforces type safety at compile time rather than runtime.

---

## Implementation: Pydantic + Instructor

Instructor is an exceptional choice when you want to keep your domain models purely within Python’s Pydantic ecosystem while leveraging automatic error-correction loops.

Here is a production-ready implementation of our invoice extraction engine using Pydantic and Instructor, complete with custom field validators to catch semantic drift (such as line-item totals not matching the invoice total).

```python
from decimal import Decimal
from typing import List, Optional
import instructor
from openai import OpenAI
from pydantic import BaseModel, Field, model_validator


class LineItem(BaseModel):
    description: str = Field(..., description="Detailed description of goods or services")
    quantity: int = Field(..., gt=0)
    unit_price: Decimal = Field(..., decimal_places=2, ge=Decimal('0.00'))
    total_price: Decimal = Field(..., decimal_places=2, ge=Decimal('0.00'))

    @model_validator(mode="after")
    def verify_line_total(self) -> "LineItem":
        expected = self.quantity * self.unit_price
        if abs(expected - self.total_price) > Decimal('0.01'):
            raise ValueError(
                f"Line total {self.total_price} does not match qty * unit_price ({expected})"
            )
        return self


class Invoice(BaseModel):
    invoice_number: str = Field(..., description="Alphanumeric invoice identifier")
    vendor_name: str = Field(..., description="Name of the issuing company")
    line_items: List[LineItem] = Field(..., min_length=1)
    subtotal: Decimal = Field(..., decimal_places=2)
    tax: Decimal = Field(..., decimal_places=2, ge=Decimal('0.00'))
    total: Decimal = Field(..., decimal_places=2)

    @model_validator(mode="after")
    def verify_invoice_totals(self) -> "Invoice":
        calculated_subtotal = sum((item.total_price for item in self.line_items), Decimal('0.00'))
        if abs(calculated_subtotal - self.subtotal) > Decimal('0.01'):
            raise ValueError(f"Sum of line items ({calculated_subtotal}) does not match subtotal ({self.subtotal})")
        
        expected_total = self.subtotal + self.tax
        if abs(expected_total - self.total) > Decimal('0.01'):
            raise ValueError(f"Subtotal + tax ({expected_total}) does not match total ({self.total})")
        return self


# Initialize Instructor-patched client
client = instructor.from_openai(OpenAI(api_key="sk-..."))

def extract_invoice(raw_text: str) -> Invoice:
    # max_retries triggers automatic self-correction loops on validation failure
    invoice = client.chat.completions.create(
        model="gpt-4o",
        response_model=Invoice,
        max_retries=3,
        messages=[
            {
                "role": "system",
                "content": "Extract structured invoice data from the provided text. Ensure all mathematical invariants hold."
            },
            {
                "role": "user",
