# Test results (actually executed)

**Automated:** `python -m pytest -q` → **14 passed** (Python 3.12, FastAPI TestClient, demo mode plus mocked LLM).
Covers: auth required/login/signup validation; invalid CSV (wrong extension, empty, missing columns, >1 MB, non-UTF-8); invalid-row detection and duplicate skipping; classification of sample rows; prompt-injection message treated as data; draft → edit → approve/reject workflow; approve-without-draft blocked; editing un-approves; export contains approved only; CSV formula neutralised; manual category; search/filter/sort; dashboard counts match data; AI mode with mocked LLM (prompt wrapping, source labels) and fallback on invalid AI output; settings, clear-all, static page and sample CSV served.

**Also run:** `node --check` on the frontend script (syntax OK); uvicorn started, `/` returned 200 and `/api/mode` returned demo mode.

**NOT executed:** no browser was available in the build sandbox (Chromium could not be downloaded), so the UI was **not** clicked through, and mobile/desktop layouts, keyboard navigation and visual polish were **not** visually verified. No real LLM call was made (no API key); AI mode is tested only with a mock. Please do a manual pass through the journey before relying on the UI.
