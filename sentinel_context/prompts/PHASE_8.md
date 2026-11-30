# PHASE 8 — API and Dashboard (L9)

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `03_ARCHITECTURE.md` (§6.3 verdict schema, §6.4, §9, §11), `05_ROADMAP_AND_STATE.md` (updated), `06_CONVENTIONS.md`

**Before pasting:** Phase 7 summary, the registry layout, `triage/verdict.py`, `explain/schema.py`, drift detector and controller public interfaces, and `pip show fastapi streamlit pydantic` versions.

---

## COPY FROM HERE

```text
You are acting as a senior backend/ML-serving engineer. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 8 GOAL: implement layer L9 — a local FastAPI service, a SQLite event store, and a Streamlit dashboard that serve the already-built pipeline. No new research code, no changes to model logic. Demo/replay uses tier S/D data from the dev stream only; official test weeks and the challenge set stay locked unless the confirmatory lock is valid (I-6).

INPUTS (paste):
<<PASTE: Phase 7 summary; registry layout; interfaces of verdict, explain, drift, controller; fastapi/streamlit/pydantic versions>>

SECURITY / SCOPE RULES (I-1, I-7):
- The API accepts ONLY EMBER feature vectors (2,568 floats, float32-castable) or references to stored rows; it must reject raw files and any non-numeric payload. No file uploads, no execution, no subprocess calls on user data.
- Bind to 127.0.0.1 by default; optional API key via env var; request size limits; NaN/Inf rejection; strict pydantic validation with clear error messages; rate limit is optional and simple.
- /retrain/trigger must be explicitly enabled by config, requires the API key, goes through the validation gate and registry, and is logged. No unauthenticated model mutation.

DELIVERABLES (complete code, no placeholders):
1. serving/schemas.py: pydantic models for requests/responses exactly matching the verdict schema (03 §6.3), explanation payload, drift status, model version info, error format.
2. serving/app.py (FastAPI) with endpoints: GET /health; GET /model/versions; POST /predict (single vector); POST /predict/batch (bounded batch size); POST /explain (verdict + group-level explanation + exemplars); GET /drift/status; GET /retrain/status; POST /retrain/trigger (guarded as above); GET /metrics (JSON: latency percentiles, counts, uncertain-rate, current model version, drift status). Load the active model/calibrator/scorers/thresholds from the registry at startup; hot-reload of a newly deployed version without dropping requests (simple, documented approach).
3. serving/store.py: SQLite event store (predictions metadata WITHOUT storing raw vectors by default, drift checks, retrain events, errors) with retention config and schema migration note; thread-safe usage under uvicorn.
4. serving/replay.py: a replay mode that streams dev-stream weeks through the live pipeline (predict -> drift update -> controller decision using delayed labels) so the dashboard has realistic data without any real malware or confirmatory data.
5. app/dashboard/ (Streamlit + Plotly), pages: Overview (current model version, health, key metrics), Triage queue (REVIEW and UNKNOWN_FAMILY items with reason codes), Calibration (reliability diagram, ECE over time), Drift timeline (scores, alerts, group attribution), Retraining log (events, gate decisions, budgets, costs), Explain (select a sample -> group contributions + exemplars), Resources (latency, RSS, model size). The dashboard reads via the API or the store, not by importing training code; handle empty-state gracefully.
6. scripts/08_serve.py, scripts/08_dashboard.py, scripts/08_replay_demo.py, scripts/08_latency_benchmark.py (single and batch latency p50/p95 and throughput on the stated CPU).
7. docs/api.md: endpoint reference with example requests/responses (feature vectors abbreviated), error codes, configuration, security notes.
8. tests: FastAPI TestClient tests for every endpoint including validation failures (wrong dimension, NaN, oversize batch, missing API key on guarded endpoints); contract test that responses validate against the schema; store tests; hot-reload test; replay determinism; ensure the app never imports modules that read confirmatory data without the lock.

CONSTRAINTS: CPU-only; minimal dependencies (already approved in 03 §9); latency target stated and measured; all config in configs/serving.yaml.

ACCEPTANCE: API runs locally and passes tests; replay demo populates the dashboard; every dashboard page renders on tier S/D replay; guarded endpoints verified; latency benchmark table produced; no raw-file path exists in the code.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md, and list what I must paste for Phase 9 (final results summary, verdict table, repo tree).
```
