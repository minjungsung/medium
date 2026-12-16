# LLM-as-a-Judge in CI/CD: Building Automated Evaluation Pipelines That Correlate with Human Preference
*Achieving high Human-Judge alignment in continuous integration by treating evaluations as deterministic, version-controlled assertions rather than vibe checks.*

Integrating Large Language Models into user-facing pipelines introduces a non-deterministic regression risk. Traditional test suites—asserting exact string matches or schema validity—fail to capture semantic correctness, tone, and instruction-following. To prevent regressions, teams deploy LLM-as-a-Judge systems inside CI/CD. However, a naive implementation fails: developers quickly lose trust when the judge exhibits positional bias, verbosity bias, or low correlation with actual human preference.

This article details the design and implementation of a production-grade LLM-as-a-Judge evaluation pipeline targeting a single, concrete workload: an enterprise SQL generation microservice that translates natural language queries into complex PostgreSQL. We will examine how to engineer an evaluation harness that achieves $\ge 85\%$ correlation with human expert preference while executing in under 3 minutes per commit.

---

### The Scenario and Constraints

**System:** A text-to-SQL service used by data analysts. Inputs are natural language prompts; outputs are parameterized PostgreSQL queries plus an execution plan validation.

**Constraints:**
1. **CI Time budget:** The evaluation pipeline must complete in $\le 180$ seconds for a pull request containing up to 50 test cases.
2. **Alignment:** The judge must exhibit $\ge 85\%$ Cohen's kappa or Spearman rank correlation against a golden dataset annotated by senior data engineers.
3. **Cost ceiling:** Evaluation cost must not exceed $\$0.05$ per test case.
4. **Determinism:** The CI pipeline must run with a temperature of $0.0$ on the judge model, utilizing structured output schemas to eliminate parsing failures.

---

### Reasoning Chain: From Vibe Checks to Assertions

1. **The Problem:** Early iterations used a single prompt asking `GPT-4o` to rate a generated SQL query from 1 to 5. This failed because of extreme score inflation (most answers received 4s or 5s) and sensitivity to prompt wording.
2. **Decomposition:** Evaluation must be broken down into orthogonal, binary, or rubricked dimensions rather than a holistic score. For SQL generation, we evaluate: *Syntax Validity* (can it parse?), *Schema Compliance* (does it use correct tables/joins?), and *Semantic Equivalence* (does it return the expected result set?).
3. **Judge Model Selection:** Using the same model family for generation and judging introduces self-bias. If `Claude 3.5 Sonnet` generates the SQL, `GPT-4o` or a specialized open-weight judge (like `Prometheus-2`) must evaluate it, or we must use execution-based validation where possible.
4. **Mitigating Biases:** We neutralize positional bias (judges favoring the first option in pairwise comparisons) by running dual evaluations with swapped inputs and averaging the logits or structured outputs.

---

### Implementation: The Evaluation Harness

The following Python implementation demonstrates a production evaluation runner that executes deterministic validation alongside structured LLM-as-a-Judge scoring, using Pydantic for rigid output parsing.

```python
import os
import json
from typing import List, Dict, Any, Optional
from pydantic import BaseModel, Field
from openai import OpenAI

client = OpenAI(api_key=os.environ.get("OPENAI_API_KEY"))

class JudgeCriterion(BaseModel):
    criterion_name: str
    passed: bool
    reasoning: str = Field(..., description="Step-by-step logical deduction for the score.")

class SQLJudgeResponse(BaseModel):
    criteria: List[JudgeCriterion]
    overall_score: float = Field(..., ge=0.0, le=1.0)
    critical_flaws: List[str]

JUDGE_SYSTEM_PROMPT = """
You are a senior database administrator and SQL auditor. 
Evaluate the generated PostgreSQL query against the reference schema, user prompt, and reference query.
You must be strict, objective, and ignore stylistic preferences that do not impact correctness or performance.
"""

def evaluate_sql_generation(
    prompt: str,
    generated_sql: str,
    reference_sql: str,
    schema_definition: str
) -> SQLJudgeResponse:
    user_content = json.dumps({
        "user_prompt": prompt,
        "schema": schema_definition,
        "reference_sql": reference_sql,
        "generated_sql": generated_sql
    })

    # Enforce temperature 0.0 and structured JSON schema output
    response = client.beta.chat.completions.parse(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": JUDGE_SYSTEM_PROMPT},
            {"role": "user", "content": user_content}
        ],
        response_format=SQLJudgeResponse,
        temperature=0.0
    )
    
    return response.choices[0].message.parsed

if __name__ == "__main__":
    # Example execution simulation
    sample_prompt = "Find the top 5 customers by total lifetime order value in 2025."
    sample_gen = "SELECT c.customer_id, SUM(o.total) as total_val FROM customers c JOIN orders o ON c.id = o.customer_id WHERE o.date >= '2025-01-01' GROUP BY c.customer_id ORDER BY total_val DESC LIMIT 5;"
    sample_ref = "SELECT customer_id, SUM(total) FROM orders WHERE date >= '2025-01-01' GROUP BY customer_id ORDER BY 2 DESC LIMIT 5;"
    sample_schema = "CREATE TABLE customers (id INT); CREATE TABLE orders (customer_id INT, total DECIMAL, date DATE);"

    result = evaluate_sql_generation(sample_prompt, sample_gen, sample_ref, sample_schema)
    print(json.dumps(result.dict(), indent=2))
```

---

### Pairwise Comparison Harness for Regressions

When validating code changes to prompts or system instructions, absolute grading fails due to rubric drift. We implement a pairwise Elo-rating evaluation harness that compares the baseline model output
