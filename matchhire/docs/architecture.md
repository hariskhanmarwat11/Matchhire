# Architecture
One FastAPI app (backend/main.py): auth, CSV parsing, AI layer (classify, make_draft, llm_json with demo rules/templates as fallback), workflow endpoints, summary/export/settings, static mount for frontend/. State: JSON-file Store. Review states: new → pending → approved/rejected; edit or regenerate returns to pending. Frontend: hash-routed vanilla JS calling /api/* with a bearer token.
Decision: no React/Node build, to keep setup to one command; trade-off is less componentisation.
