# AI-Powered Sports Engagement Content Agent

A Streamlit app that generates Instagram-ready sports engagement content —
MCQs, True/False, This-or-That polls, Fill-in-the-Blank, and
Guess-the-Number — grounded in retrieved facts (web search + a local
ChromaDB knowledge base), independently re-verified against a fresh web
search before being shown to the user, and exported as ready-to-post
Instagram cards.

## What it does

1. Pick a sport, difficulty, and one or more content types in the sidebar.
2. The app retrieves supporting facts — either from a local ChromaDB vector
   store (stable/historical facts) or a live web search via Tavily (fresh,
   volatile facts like recent records) — and asks the LLM (Groq, using
   `openai/gpt-oss-120b` by default) to generate a structured item from that
   context.
3. The generated item is validated against a Pydantic schema, then
   independently re-checked with a **second, separate web search** on the
   specific claim before it's accepted — this catches stale or hallucinated
   facts that made it past the first retrieval step.
4. Duplicate/near-duplicate facts (tracked in SQLite) are avoided across
   requests and sessions.
5. Each item can be downloaded as a 1080×1080 Instagram card (correct answer
   never printed on the image — matches how a real quiz/poll post works) or
   exported in bulk as a ZIP.
6. A one-click "Weekly Calendar" mode generates a full 7-day content
   rotation instead of a flat batch, so content type varies day to day.

## Features

- **5 content types**, each with its own prompt template and Pydantic
  schema (`templates/prompt_templates.py`, `schemas/content_schemas.py`).
- **Hybrid retrieval**: ChromaDB first for stable facts, web search for
  anything time-sensitive (Guess-the-Number, Hard difficulty), with
  automatic fallback to web search if the vector DB doesn't have enough
  matching documents yet.
- **Independent web verification** — every generated claim is checked
  against a *fresh*, separately-fetched search result, not just trusted
  from the original retrieval. The verification badge (✅ verified /
  ⚠️ unverified) and reason are shown both on the dashboard and printed on
  the exported Instagram card.
- **Semantic-aware dedup** across all content types per sport (SQLite-backed,
  persists across restarts).
- **Retry-with-error-injection**: on a schema validation failure or a failed
  verification check, the specific error is fed back into the next
  generation attempt so the LLM can self-correct instead of hard-failing.
- **Reveal-answer UX** on the dashboard — answers are hidden until the user
  clicks "Reveal," matching how a real Instagram quiz behaves.
- **Weekly content calendar** with a sensible default rotation (This-or-That
  to open/close the week, MCQ/True-False/Fill-blank midweek,
  Guess-the-Number as a change of pace).
- **Batch ZIP export** of Instagram cards for a batch or a full week.

## Setup

```bash
cd sports_agent
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in GROQ_API_KEY and TAVILY_API_KEY
python seed_chroma.py  # one-time: seeds the vector DB with starter facts
streamlit run app.py
```

- Get a free Groq API key at https://console.groq.com/keys
- Get a free Tavily API key at https://tavily.com

## Architecture

```
User request (sport, difficulty, type[s], batch size)
        │
        ▼
  generate_batch() ── cycles through content types for mixed batches
        │
        ▼
  generate_item()
        │
        ├─► retrieve_context()  [core/retrieval.py]
        │     - This-or-That -> skip retrieval (opinion-based)
        │     - Guess-the-Number / Hard difficulty -> web search (Tavily)
        │     - else -> ChromaDB first; fall back to web search if too few hits
        │
        ├─► fill type-specific prompt template  [templates/prompt_templates.py]
        │
        ├─► call the LLM (Groq, openai/gpt-oss-120b)
        │
        ├─► parse JSON -> validate against Pydantic schema  [schemas/content_schemas.py]
        │     on failure: retry (up to 3x) with the validation error appended to the prompt
        │
        ├─► independently re-verify the claim against a fresh web search
        │     on failure: retry with a different fact
        │
        ├─► check dedup store (SQLite)  [core/dedup.py]
        │     on repeat: retry with an "avoid this" instruction
        │
        └─► record + return validated, verified item
```

## Project structure

```
sports_agent/
├── app.py                        # Streamlit dashboard
├── seed_chroma.py                # one-time ChromaDB seeding script
├── schemas/content_schemas.py    # Pydantic models, one per content type
├── templates/prompt_templates.py # one prompt template per content type
├── core/
│   ├── retrieval.py              # web search / ChromaDB routing
│   ├── dedup.py                  # SQLite freshness/dedup store
│   ├── generator.py              # orchestration: retrieve -> prompt -> validate -> verify -> retry
│   ├── insta_card.py             # renders items as Instagram-style PNG cards
│   └── auto_seed.py              # helper for seeding/expanding the knowledge base
└── data/                         # chroma_store/ + history.db (created at runtime)
```

## Design notes

- **Type-specific templates + schemas** instead of one generic prompt: each
  content type has a structurally different output shape (2 options vs 4, a
  boolean vs a number), so separating them keeps each easy to tune and
  validate independently.
- **Routing heuristic (web vs ChromaDB)**: recent/volatile facts go to web
  search; everything else tries the vector DB first since it's cheaper and
  faster, falling back to web search on a cold/thin knowledge base.
- **SQLite for dedup**, not in-memory state, so freshness holds up across
  app restarts and sessions.
- **Verification is a second, independent search** — not a re-use of the
  original retrieval context — specifically so it can catch cases where the
  original context was fine but the LLM still drifted or hallucinated.

## Known limitations

- ChromaDB starts with a small seed set (`seed_chroma.py`); retrieval
  quality depends on how much it's expanded.
- Source citation is retrieval-level ("which search fed this item"), not
  claim-level per-sentence attribution.
- Guess-the-Number's tolerance range is left to the LLM's judgment rather
  than a programmatic rule.
- No caching layer — every generation hits the LLM plus a retrieval call and
  a verification call. Fine for a demo; worth adding a cache keyed on
  (sport, type, difficulty) at scale.