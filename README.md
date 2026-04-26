# LangExtract Tutorial: Structured Extraction from Unstructured Text

> **LangExtract** is an open-source library by Google that uses LLMs to pull structured,
> schema-defined data out of any unstructured text. Every result is anchored to the
> exact span in the source document.

---

## Why this matters

The vast majority of information in the world is locked inside **unstructured text**:
PDFs, emails, contracts, reports, clinical notes, regulatory circulars, customer reviews,
news articles, chat transcripts. Accessing that information at scale normally requires either:

- manual reading (slow, expensive, doesn't scale), or
- classical NLP (regex, spaCy NER), which is brittle, hard to maintain, and requires labeled training data.

LangExtract offers a third path: **instruct an LLM with a few examples, run it over your
documents, get back structured JSON anchored to the original text**.

---

## What you can extract with LangExtract

LangExtract is domain-agnostic. The same API works across all of these:

| Domain | What to extract | Example attributes |
|---|---|---|
| **Legal / Regulatory** | obligations, deadlines, sanctions, references | `normative_source`, `obligated_party`, `days_numeric` |
| **Medical / Clinical** | diagnoses, drugs, dosages, vital signs, allergies | `active_ingredient`, `route_of_administration`, `within_normal_range` |
| **Financial / Contracts** | parties, amounts, clauses, SLA, payment terms | `vat_included`, `frequency`, `maximum_amount` |
| **News / Media** | people, organizations, events, locations, figures | `role`, `relation_type` |
| **E-commerce Reviews** | pros, cons, features, competitor mentions, ratings | `sentiment`, `intensity`, `source` |
| **HR / Job Postings** | roles, skills, salary, benefits, requirements | `seniority`, `mandatory`, `currency` |
| **Emails / Support Tickets** | intent, urgency, entities, action items | `priority`, `category` |
| **Scientific Papers** | hypotheses, methods, results, citations | `study_type`, `p_value` |
| **Food / Nutrition Labels** | ingredients, allergens, nutritional values | `unit`, `daily_dose` |
| **Real Estate Listings** | location, price, features, dimensions | `sqm`, `floor`, `energy_class` |

The only requirement: you can describe what you want in plain English,
and you can provide one realistic annotated example.

---

## How LangExtract works

```
 Unstructured text
       │
       ▼
 ┌─────────────────────────────────────────┐
 │  Chunking  (max_char_buffer)            │  Text is split into overlapping windows
 │  → chunk 1, chunk 2, chunk 3 …          │  so no entity is cut at a boundary
 └─────────────────────────────────────────┘
       │
       ▼ (repeated extraction_passes times)
 ┌─────────────────────────────────────────┐
 │  LLM call per chunk                     │  Model sees: prompt + few-shot examples
 │  (Gemma 4 / Gemini / GPT-4o)            │  + current chunk → returns JSON extractions
 └─────────────────────────────────────────┘
       │
       ▼
 ┌─────────────────────────────────────────┐
 │  Source verification                    │  Every extraction is matched back to its
 │  → char offset in original doc          │  exact position in the source text
 └─────────────────────────────────────────┘
       │
       ▼
 AnnotatedDocument  →  DataFrame / JSONL / HTML visualization
```

**Key guarantee:** if an entity cannot be anchored to an exact span in the original text,
it is discarded. This eliminates hallucinations at the output level.

### Output preview

![Interactive HTML visualization, with each entity class highlighted directly in the source text](assets/output.png)

---

## Project structure

```
langextract_tutorial/
├── README.md                    ← you are here
├── langextract_tutorial.ipynb   ← step-by-step tutorial notebook
├── requirements.txt             ← pinned dependencies
├── data/
│   └── sample_legal_texts.txt  ← three sample regulatory documents (swap in your own)
└── output/                      ← generated at runtime (gitignored)
    ├── legal_extractions.jsonl
    ├── legal_visualization.html
    ├── legal_extractions.csv
    └── legal_extractions.xlsx
```

---

## Quick start

### 1. Install dependencies

```bash
pip install langextract pandas openpyxl
```

### 2. Set up Ollama (local, no API key needed)

```bash
# Install from https://ollama.com
ollama pull gemma4
ollama serve          # keep running in a separate terminal
```

### 3. Or use a cloud model

```bash
# Google Gemini
export GOOGLE_API_KEY="your-key"
# model_id="gemini-2.5-flash"

# OpenAI
pip install langextract[openai]
export OPENAI_API_KEY="your-key"
# model_id="gpt-4o"
```

### 4. Open the notebook and run all cells

```bash
jupyter notebook langextract_tutorial.ipynb
```

---

## Core API

```python
import langextract as lx

doc = lx.extract(
    text_or_documents = "your text here",    # str or list[str] for batch
    prompt_description = "Extract X, Y, Z…", # plain-text schema description
    examples = [                              # at least 1 few-shot example
        lx.data.ExampleData(
            text = "example sentence",
            extractions = [
                lx.data.Extraction(
                    extraction_class = "entity_type",
                    extraction_text  = "exact span",
                    attributes       = {"key": "value"}
                )
            ]
        )
    ],
    model_id          = "gemma4",
    model_url         = "http://localhost:11434",  # Ollama endpoint
    extraction_passes = 1,    # increase for denser text
    max_char_buffer   = 400,  # chunk size; smaller = faster per call
)

# Access results
for entity in doc.extractions:
    print(entity.extraction_class, entity.extraction_text, entity.attributes)
```

---

## Tuning guide

| Symptom | Fix |
|---|---|
| Timeout on Ollama | Reduce `max_char_buffer` (try 300–400) |
| Low recall — missing entities | Increase `extraction_passes` to 2–3 |
| Wrong entity boundaries | Add negative examples to your `ExampleData` |
| Attributes missing | Be explicit in `prompt_description` about which attributes to fill |
| Overlapping spans | Add "Do NOT overlap entity spans" to your prompt |

---

## License

LangExtract is released by Google under the Apache 2.0 License.  
Source: https://github.com/google/langextract
