# Structured Outputs in Production: Eliminating Schema Drift with Pydantic, Instructor, and BAML
*Bridging the deterministic-probabilistic divide requires moving schema enforcement from runtime prompt hopes to compile-time type systems and domain-specific LLM languages.*

---

## The Production Reality of Schema Drift

For years, senior engineers have treated LLM outputs as string-ly typed variables wrapped in JSON parsing blocks, wrapped in `try/except` blocks, wrapped in retries. When downstream consumers alter a database schema or a domain model evolves, the traditional LLM pipeline breaks silently. The model hallucinates an extra key, renames a nested field from `user_id` to `accountIdentifier`, or drops an array item. These structural shifts—schema drift—silently bypass unit tests because they manifest only when stochastic decoding paths hit edge-case prompts.

Relying on system prompts telling an LLM to "return valid JSON matching this schema" is an architectural anti-pattern. Prompts are soft constraints; modern production systems demand hard constraints. 

To achieve deterministic reliability over probabilistic models, we must push schema definition down into the type system and compile-time artifacts. In this article, we dissect how to eliminate schema drift using three distinct patterns: **Pydantic** for runtime boundary validation, **Instructor** for programmatic patching via OpenAI/Anthropic function calling, and **BAML** (Boundary AI Modeling Language) for decoupling prompt logic and output structures into a compiled, strongly-typed intermediate representation.

---

## The Scenario: Automated Incident Post-Mortem Extraction

We will examine a single production workload: an asynchronous microservice that ingests raw, unstructured engineering post-mortem write-ups (Markdown and Slack threads) and extracts a structured, relational payload to persist in a PostgreSQL database for trend analysis.

Our target schema requires nested entities, enums, confidence scores, and strict validation rules:
- Incident severity (`SEV-1` through `SEV-4`)
- A timeline of events with ISO-8601 timestamps
- A list of root causes categorized by an enumerated taxonomy
- Action items with assignees and due dates

Let's look at how this is modeled and enforced across three generations of tooling.

---

## Evolution of Implementation: Pydantic, Instructor, and BAML

### Phase 1: Pydantic as the Ground Truth
Pydantic v2 is the lingua franca of Python data validation. Before engaging any LLM client, our domain models must be expressed cleanly with exhaustive validation constraints.

```python
from datetime import datetime
from enum import Enum
from typing import List, Optional
from pydantic import BaseModel, Field, field_validator

class SeverityLevel(str, Enum):
    SEV_1 = "SEV-1"
    SEV_2 = "SEV-2"
    SEV_3 = "SEV-3"
    SEV_4 = "SEV-4"

class RootCauseCategory(str, Enum):
    INFRASTRUCTURE = "infrastructure"
    CODE_DEFECT = "code_defect"
    CONFIG_DRIFT = "config_drift"
    THIRD_PARTY = "third_party"
    HUMAN_ERROR = "human_error"

class TimelineEvent(BaseModel):
    timestamp: datetime = Field(description="UTC timestamp of the event")
    description: str = Field(min_length=10, description="Concise summary of what occurred")

class ActionItem(BaseModel):
    task: str
    owner: str = Field(description="Slack handle or team name")
    due_date: str = Field(pattern=r"^\d{4}-\d{2}-\d{2}$", description="YYYY-MM-DD format")

class PostMortemExtraction(BaseModel):
    incident_id: str = Field(description="Unique tracking identifier, e.g., INC-8492")
    severity: SeverityLevel
    summary: str = Field(min_length=20, max_length=500)
    timeline: List[TimelineEvent] = Field(min_length=1)
    root_cause_categories: List[RootCauseCategory]
    action_items: List[ActionItem] = Field(min_length=1)
    extraction_confidence: float = Field(ge=0.0, le=1.0)

    @field_validator("extraction_confidence")
    @classmethod
    def validate_confidence(cls, v: float) -> float:
        if v < 0.7:
            raise ValueError("Extraction confidence too low for automated ingestion.")
        return v
```

### Phase 2: Instructor for Programmatic Patching
Instructor wraps standard API clients (like `openai` or `anthropic`) to inject Pydantic models directly into native function/tool-calling schemas, handling validation loops and self-correction automatically.

```python
import os
import instructor
from openai import OpenAI
from pydantic import ValidationError

client = instructor.from_openai(
    OpenAI(api_key=os.environ["OPENAI_API_KEY"]),
    mode=instructor.Mode.JSON_SCHEMA,
)

def extract_post_mortem(raw_text: str) -> PostMortemExtraction:
    try:
        response = client.chat.completions.create(
            model="gpt-4o",
            response_model=PostMortemExtraction,
            messages=[
                {
                    "role": "system",
                    "content": "You are a senior site reliability engineer extracting structured data from incident logs.",
                },
                {"role": "user", "content": raw_text},
            ],
            max_retries=3,
            temperature=0.0,
        )
        return response
    except ValidationError as e:
        # Falls back here only if max_retries are exhausted
        raise RuntimeError(f"Failed to extract post-mortem after self-correction: {e}") from e
```

### Phase 3: BAML for Decoupled Compilation
While Instructor is powerful, it binds your prompt engineering tightly to your Python application code. For enterprise systems where prompt logic spans multiple teams, **BAML** moves data structures and prompts into a dedicated DSL that compiles into native Python (or TypeScript/Ruby) code with zero runtime parsing overhead.

Here is the equivalent BAML definition (`post_mortem.baml`):

```baml
