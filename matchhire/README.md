# MatchHire AI

An AI-assisted recruitment inbox. Import candidate messages (CSV), classify them, get suggested replies, then **review, edit, approve or reject** each one. Only approved replies can be exported. Nothing is ever sent automatically.

## Features
Landing page · sign-up/sign-in · dashboard (live metrics) · inbox with search, category/status filters and sorting · message detail with editable category and explanation · reply editor (edit, regenerate, approve, reject) · CSV import with validation and preview · approved-only CSV export · settings (company name, signature, recruitment context) · demo mode and real-LLM mode.

## Stack
Python 3.10+ · FastAPI · httpx (Anthropic Messages API) · pytest. Frontend: one dependency-free `frontend/index.html` (vanilla JS + CSS) served by FastAPI, so there is no Node build step. Data is stored in `data/store.json` (single workspace, local use).

## Install and run
```bash
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                 # optional; leave the key empty for demo mode
uvicorn backend.main:app --reload --port 8000
```
Open http://localhost:8000 (frontend and API are served together; API docs at /docs). Create an account, then Import and use `sample_data/sample_messages.csv`.

## Tests
```bash
source .venv/bin/activate
python -m pytest -q
```

## Demo mode vs AI mode
- **Demo mode** (no `ANTHROPIC_API_KEY`): keyword rules classify messages and approved templates produce replies. The sidebar shows "Demo mode" and every draft is labelled "Demo template — not an LLM".
- **AI mode**: put your key in `.env` (`ANTHROPIC_API_KEY=...`, optional `ANTHROPIC_MODEL`) and restart. The key stays on the server. If an AI call fails or returns invalid output, the app falls back to demo logic and says so on the item.

## Safety design
Candidate text is wrapped in `<candidate_message>` tags and declared untrusted in prompts; replies start from approved templates and the prompt forbids inventing dates, salaries or requirements; category output is validated against the fixed list; export contains approved drafts only and neutralises spreadsheet formulas; editing an approved reply returns it to review. Use synthetic data only.

## Limitations
See `docs/quality_review.md` and `docs/test_results.md`.
