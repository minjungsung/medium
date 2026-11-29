# Zero-Drift LLM Pipelines: Enforcing Types at the Inference Boundary with Pydantic, Instructor, and BAML
*A senior engineer's guide to eliminating schema drift and type mismatch in production LLM orchestration without sacrificing tail latency.*

If your production LLM pipeline relies on system prompts instructing the model to "please output valid JSON," you are playing Russian roulette with your serialization layer. Prompt-based schema enforcement fails silently under pressure, truncating arrays, mutating nested types, and introducing subtle drift between your application data models and the LLM's outputs. 

The thesis is straightforward: **Production-grade LLM applications require structural guarantees enforced at the wire protocol and decoding layers, not via prompt engineering.** 

In this article, we dissect a real-world scenario: a high-throughput financial document extraction service processing 50 invoices per second. We will evaluate how to design, implement, and operate zero-drift pipelines using three modern approaches: native Pydantic validation via function calling, Instructor, and BAML (Boundary Action Markup Language).

---

### The Scenario and Constraints

**Workload:** Automated Invoice Line-Item Extraction API.
* **Input:** Raw OCR text blobs from diverse, unstructured supplier invoices (averaging 4,000 tokens per document).
* **Output:** A strict, nested JSON payload containing vendor metadata, tax breakdowns, and an array of line items with computed totals.
* **SLA:** P95 latency under 1,200ms, zero JSON parsing failures, and 100% type safety against the downstream accounting database schema.

#### Reasoning Chain
1. **Constraints:** We cannot tolerate deserialization exceptions in our worker processes. If an LLM returns a string instead of a float for a line-item price, the database write must not fail at the ORM layer; it must be caught, retried, or corrected deterministically.
2. **Design Options:** 
   - *Option A:* Native OpenAI/Anthropic JSON Mode + Pydantic validation (relying on model compliance).
   - *Option B:* Instructor (wrapping client libraries with Pydantic for automated retries on validation failure).
   - *Option C:* BAML (a dedicated domain-specific language for LLM function signatures that compiles directly to typed client code and enforces syntax via token masking).
3. **Selection:** For maximum throughput and zero-drift maintenance across multi-model providers, compiled schema boundary languages like BAML outperform runtime-heavy Python wrappers, while Instructor remains the gold standard for pure Python codebases that require dynamic schema generation.

---

### Implementation: Comparing Approaches

Let us examine how to implement the exact same extraction schema across our three tools.

#### 1. Pydantic + Native Function Calling
The baseline approach uses the provider's native structured outputs feature coupled with standard Pydantic models.

```python
from decimal import Decimal
from typing import List, Optional
from pydantic import BaseModel, Field, field_validator
import openai

class LineItem(BaseModel):
    description: str = Field(description="Detailed item description from invoice")
    quantity: Decimal = Field(description="Quantity billed, must be precise")
    unit_price: Decimal = Field(description="Price per single unit")
    total_price: Decimal

    @field_validator('total_price', mode='after')
    @classmethod
    def validate_totals(cls, v: Decimal, values) -> Decimal:
        # Note: field validation across fields requires model_validator in Pydantic v2
        return v

class InvoiceExtraction(BaseModel):
    invoice_number: str
    vendor_name: str
    line_items: List[LineItem]
    subtotal: Decimal
    tax_amount: Decimal
    total_amount: Decimal

client = openai.OpenAI()

def extract_invoice_native(ocr_text: str) -> InvoiceExtraction:
    response = client.beta.chat.completions.parse(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": "Extract structured data from the invoice."},
            {"role": "user", "content": ocr_text}
        ],
        response_format=InvoiceExtraction,
    )
    return response.choices[0].message.parsed
```

#### 2. Instructor: Automated Validation & Self-Correction Loops
When the LLM hallucinates an invalid field type, native parsers throw an exception. Instructor catches Pydantic validation errors, injects the error stack trace back into the LLM context, and forces a repair turn.

```python
import instructor
from pydantic import BaseModel, Field
from openai import OpenAI
from decimal import Decimal
from typing import List

class LineItem(BaseModel):
    description: str
    quantity: int
    unit_price: float
    total_price: float

class InvoiceExtraction(BaseModel):
    invoice_number: str
    vendor_name: str
    line_items: List[LineItem]
    total_amount: float

# Patch the OpenAI client with instructor
client = instructor.from_openai(OpenAI())

def extract_invoice_instructor(ocr_text: str) -> InvoiceExtraction:
    # max_retries ensures internal loop handles validation failures automatically
    return client.chat.completions.create(
        model="gpt-4o",
        response_model=InvoiceExtraction,
        messages=[
            {"role": "system", "content": "You are an expert invoice parser."},
            {"role": "user", "content": ocr_text}
        ],
        max_retries=3, 
    )
```

#### 3. BAML: Schema Compilation at the Boundary
BAML separates the prompt and type definition from application code. It compiles types into strongly-typed client functions for Python, TypeScript, and other languages, guaranteeing that the model output matches the schema definition before tokens hit your application code.

```baml
// baml_src/invoice.baml

class LineItem {
  description string
  quantity float
  unit_price float
  total_price float
}

class InvoiceExtraction {
  invoice_number string
  vendor_name string
  line_items LineItem[]
  total_amount float
}

function ExtractInvoice(ocr_text: string) -> InvoiceExtraction {
  client GPT4o
  prompt #"
    Extract the following invoice
