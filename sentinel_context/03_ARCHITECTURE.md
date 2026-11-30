# 03 — Architecture (layers, components, contracts, stack, repo layout)

> Part of the Sentinel-Shift context pack. Section numbers (§) are stable across files — see `00_INDEX.md` for the §→file map. Evidence tags: **[V]** verified via web lookup (re-read before citing), **[M]** from memory (verify in Phase 1), **[E]** estimate (measure in Phase 0).

## 6. System architecture

### 6.1 Layers and data flow

```
EMBER2024 feature store (memmap, weekly-ordered)
        │
  [L0 Data/Stream]  weekly batch simulator, label-delay queue, tiered subsampling
        │
  [L1 Feature]      group index map, optional feature selection (importance-based)
        │
  [L2 Models]       Detector (binary) ─┐   Family classifier (closed-set, top-K families)
        │                              │
  [L3 Calibration]  post-hoc calibrators, rolling recalibration window
        │
  [L4 Uncertainty / Open-set scorers]  pluggable: MSP, entropy, energy, kNN, Mahalanobis, conformal p-value
        │
  [L5 Triage/Verdict]  ACCEPT_MALWARE | ACCEPT_BENIGN | UNKNOWN_FAMILY | REVIEW (abstain)
        │
  [L6 Drift Monitor]  label-free (features, scores, uncertain-rate) + label-delayed (error-rate)
        │
  [L7 Retrain Controller]  policy engine + budgets + sample selection + validation gate + model registry
        │
  [L8 Explainer]  group-level TreeSHAP, exemplar neighbors, drift attribution
        │
  [L9 Serving]  FastAPI + SQLite event log + Streamlit dashboard
```

### 6.2 Component decisions (defaults; change only via §15)

| Component | Default | Alternatives (ablation/baseline only) |
|---|---|---|
| Detector | **LightGBM** binary | Logistic regression (floor), Random Forest/ExtraTrees, small MLP (needed only for neural OOD baselines) |
| Family classifier | **Top-K families (K ≤ ~40, set in Phase 0 audit) LightGBM multiclass on feature-selected subset** | Small MLP; prototype/kNN classifier. Decide by Phase 3 CPU benchmark (D-03) |
| Calibration | Platt/temperature on raw score; isotonic; Venn–Abers; selected on validation | Beta calibration |
| Open-set scorers | MSP/entropy, energy (from raw logits), Mahalanobis (shrinkage covariance, top-feature space), kNN (random-projected top features), conformal nonconformity | Isolation Forest, one-class SVM, CADE-style autoencoder (Could-have) |
| Label-free drift | Per-feature-group PSI/KS (Holm-corrected), classifier two-sample test (small LightGBM domain classifier), MMD on random projections, score-distribution KS, uncertain-rate | ADWIN/Page–Hinkley on streams (own implementation or `river` if install is clean) |
| Label-delayed drift | ADWIN/DDM on error rate once labels arrive | — |
| Retraining candidates | (a) full retrain on sliding window, (b) LightGBM warm-start continuation, (c) frozen model + recalibration only | Pseudo-labeling (ADAPT-style) = Could-have |
| Sample selection | Random, uncertainty, uncertainty + diversity (cluster/k-center) | — |
| Deployment gate | Candidate must not regress on canary/holdout (TPR@1 %FPR, ECE) vs current, otherwise rollback | — |
| Explainability | TreeSHAP aggregated to **feature groups** (byte histogram, byte-entropy, strings, header/optional header, section, imports, exports, data directories, DOS/Rich header, Authenticode, parse warnings) + nearest-neighbor exemplars with their labels | Per-feature SHAP for top features (diagnostic only) |
| Serving | FastAPI + pydantic, SQLite | — |
| Dashboard | Streamlit + Plotly | Gradio |

### 6.3 Verdict schema (data contract)

| Field | Meaning |
|---|---|
| `p_malware` | calibrated probability |
| `calibrator_version` | which calibrator produced it |
| `family_top1`, `family_probs_topk` | closed-set family prediction (malicious-predicted only) |
| `unknown_score`, `unknown_threshold` | open-set score and operating threshold |
| `verdict` | one of ACCEPT_MALWARE, ACCEPT_BENIGN, UNKNOWN_FAMILY, REVIEW |
| `reason_codes` | e.g., LOW_CONFIDENCE, HIGH_UNKNOWN_SCORE, DRIFT_ALERT_ACTIVE |
| `drift_status` | NORMAL / WARNING / DRIFT with window id |
| `explanation` | top feature groups with signed contributions; k nearest exemplars |
| `model_version`, `latency_ms` | provenance & cost |

### 6.4 Retraining decision logic (conceptual)

Inputs each week: drift signals, uncertain-rate, label budget remaining, CPU budget, time since last retrain, labels that have arrived (after delay). Policy outputs: `NO_ACTION | RECALIBRATE_ONLY | REQUEST_LABELS(n, strategy) | RETRAIN(candidate_type)`. After retraining: validation gate → deploy or rollback → recalibrate → reset drift reference window. All decisions logged to the event store with reasons.

---

## 9. Technology stack (CPU-first, free)

- **Language:** Python 3.11 (or 3.12; pin after Phase 0 compatibility check).
- **Core:** numpy, pandas or polars, pyarrow, scipy, scikit-learn, **lightgbm**, joblib, psutil.
- **Data:** `thrember` (EMBER2024 tooling; installs from GitHub **[V]**), huggingface_hub.
- **Explainability:** shap (TreeExplainer).
- **Drift:** own implementations of PSI/KS/MMD/ADWIN; `river` only if clean install and needed.
- **Conformal/Venn–Abers:** own implementation (small) or lightweight libs after Phase 1 check.
- **Serving/UI:** fastapi, uvicorn, pydantic, sqlite3, streamlit, plotly, matplotlib.
- **Quality:** pytest, ruff; type hints throughout; Makefile for commands.
- **Config & tracking:** YAML + pydantic-settings; run manifest (git hash, seed, config hash, timings, hardware) saved as JSON + Parquet. No external experiment-tracking service.
- **Lock:** `requirements.txt` + lock file; record versions in every run manifest.

---

## 11. Repository structure (planned; created in later phases)

```
sentinel-shift/
├─ docs/context/               # this context pack (00_INDEX … 06_CONVENTIONS, prompts/)
├─ README.md
├─ pyproject.toml / requirements.txt / Makefile
├─ configs/                    # yaml: data tiers, models, scorers, drift, policies, serving
├─ src/sentinel_shift/
│  ├─ data/        # acquisition, vectorization wrappers, manifests, stream simulator, label-delay queue
│  ├─ features/    # group index map, selection
│  ├─ models/      # detector, family classifier, registry
│  ├─ calibration/ # calibrators, rolling recalibration
│  ├─ openset/     # scorers (msp, energy, knn, mahalanobis, conformal)
│  ├─ drift/       # label-free + label-delayed detectors
│  ├─ retrain/     # policies, sample selection, validation gate, controller
│  ├─ explain/     # group-level shap, exemplars
│  ├─ eval/        # metrics, protocols P1–P7, stats, plotting
│  ├─ serving/     # fastapi app, schemas, event store
│  └─ utils/       # seeding, profiling, logging, config
├─ app/dashboard/              # streamlit
├─ scripts/                    # CLI entry points per phase
├─ experiments/                # protocol configs + result manifests
├─ results/                    # figures, tables, run manifests (gitignored heavy files)
├─ tests/                      # unit + integration (tier S data), no network
├─ docs/                       # architecture, protocol, reproducibility, API
└─ paper/                      # outline, figures, bib
```

---

