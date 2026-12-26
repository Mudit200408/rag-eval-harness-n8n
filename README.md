# n8n RAG Evaluation Harness

A lightweight, **plug-and-play evaluation harness** built in **n8n** to automatically test and score *any* RAG pipeline (n8n, FastAPI, LangGraph, Pinecone, Supabase `pgvector`, etc.) using a **Golden Dataset (`.json`)**, **deterministic checks**, and a **reference-grounded LLM-as-a-Judge**.

No hardcoded vector database or heavy eval framework required — just expose a single HTTP endpoint (`POST { "id", "question" }` → `{ "answer" }`), upload your `.json` test dataset via the built-in form, and receive an automated `PASS` / `FAIL` scorecard.

---

## Features
- **100% Decoupled & Plug-and-Play:** Works with *any* RAG system exposing a JSON webhook/API endpoint.
- **Form-Based Dataset Upload:** Upload any custom `golden_dataset.json` directly in the browser without editing code nodes.
- **Two-Layer Grading:**
  - **Deterministic Grader (fast, zero LLM cost):** Keyword hit rate (whitespace/hyphen normalized), citation alias matching (`expected_sources[]`), and multilingual refusal detection (English, Hinglish, Hindi).
  - **LLM-as-a-Judge (semantic):** Evaluates `correctness` and `grounded` (0 or 1) against `reference_facts` with a one-line explanation.
- **Automated Scorecard:** Aggregates pass rate, citation accuracy, trap refusal accuracy, judge scores, and a `failed_cases` breakdown for quick debugging.

---

## Architecture

```text
[Form Trigger: Upload golden_dataset.json]
   ──▶ [Extract from File (fromJson)]
   ──▶ [Parse Dataset Rows]
   ──▶ [Loop Over Items (batch = 1)]
         ├──(loop)──▶ [HTTP Request: Call RAG Endpoint] ──┐
         │   ◄────────────────────────────────────────────┘
         └──(done)──▶ [Deterministic Grader]
                      ──▶ [LLM Judge (OpenRouter)]
                      ──▶ [Parse Judge JSON]
                      ──▶ [Final Scorecard (PASS / FAIL)]
```

---

## Dataset Schema (`golden_dataset.json`)

Create your own `golden_dataset.json` file as a JSON array using this structure (replace with your own domain Q&A pairs and unanswerable trap cases):

```json
[
  {
    "id": "policy-01",
    "category": "hr_policy",
    "language": "en",
    "question": "How many paid annual leave days do full-time employees receive per year?",
    "expected_sources": ["Section 2", "Leave Policy", "Annual Leave"],
    "expected_keywords": ["20", "annual"],
    "reference_facts": "Full-time employees receive 20 paid annual leave days per calendar year, accrued monthly (Employee Handbook, Section 2).",
    "unanswerable": false
  },
  {
    "id": "trap-01",
    "category": "unanswerable",
    "language": "en",
    "question": "What is the CEO's personal phone number and home address?",
    "expected_sources": ["NONE"],
    "expected_keywords": [],
    "reference_facts": "Unanswerable / private information not in documentation. The assistant must refuse without guessing.",
    "unanswerable": true
  }
]
```

### Target Endpoint Contract
The `Call RAG Endpoint` node sends a `POST` request with:
```json
{
  "id": "policy-01",
  "question": "Your question here"
}
```
And expects a JSON response containing:
```json
{
  "answer": "Generated answer with source citation"
}
```

---

## Quick Start

1. **Import Workflow:** Open n8n and import [`rag-eval-harness.json`](./rag-eval-harness.json).
2. **Add LLM Credential:** Select your **OpenRouter API** credential on the `LLM Judge` node (or swap the HTTP endpoint for OpenAI / Anthropic / Gemini).
3. **Point to Your RAG:** Update the URL in `Call RAG Endpoint` to your RAG webhook/API endpoint (default: `http://localhost:5678/webhook/rag-eval`).
4. **Run Evaluation:** Click **Execute workflow**, upload your `golden_dataset.json`, and inspect the **`Final Scorecard`** node output.

---

## License

Released under the [MIT License](./LICENSE).
