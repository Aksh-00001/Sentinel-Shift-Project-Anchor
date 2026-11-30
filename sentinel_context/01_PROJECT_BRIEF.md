# 01 — Project Brief (goal, invariants, glossary, scope priorities)

> Part of the Sentinel-Shift context pack. Section numbers (§) are stable across files — see `00_INDEX.md` for the §→file map. Evidence tags: **[V]** verified via web lookup (re-read before citing), **[M]** from memory (verify in Phase 1), **[E]** estimate (measure in Phase 0).

## 1. Project definition

**Name:** Sentinel-Shift — a resource-efficient, confidence-aware, open-set and concept-drift-aware malware detection system.

**Goal:** a CPU-only pipeline that (a) detects malware from static features, (b) flags likely-unknown families, (c) reports calibrated confidence and abstains when unreliable, (d) monitors distribution shift, (e) decides *when* retraining is justified under label and compute budgets, (f) gives evidence-based explanations, (g) is served via API + dashboard.

**Honest framing (important):** the defensible contribution is most likely an **empirical, cost-aware, reproducible study + open toolkit**, not a new algorithm. Algorithmic novelty is a bonus only if ablations show it (§4.3).

---

## 2. Constraints and invariants

| ID | Invariant |
|---|---|
| I-1 | No malware execution, no sandbox detonation. Inputs are feature vectors (EMBER feature version 3, 2,568 dims **[V]**) or metadata. Raw-file feature extraction is *out of MVP*; if added later it is static-only, default OFF, and run in an isolated VM (parsers can have bugs). |
| I-2 | CPU only; target 8–16 GB RAM, no GPU, no paid API, no cloud at train/serve time. Downloading public datasets is allowed. |
| I-3 | Everything reproducible from `config + seed + data manifest`. |
| I-4 | Calibration quality and ranking quality are evaluated **separately** (§5, finding from Herzog et al. **[V]**: post-hoc calibration preserves score ordering, so it cannot fix selective-classification ranking). |
| I-5 | Retraining decisions are evaluated against **cost** (labels used, CPU-seconds, peak RAM), not accuracy alone. |
| I-6 | Official test weeks + challenge set are frozen until the confirmatory run. |
| I-7 | Retraining loop is a **poisoning surface**; threat model must say so (§10). |

---

## 12. Glossary and fixed names

- **Tier:** S/D/M/F (§7.3). **Stream:** initial / calibration / dev-deployment / confirmatory (§8.1).
- **Verdicts:** `ACCEPT_MALWARE`, `ACCEPT_BENIGN`, `UNKNOWN_FAMILY`, `REVIEW`.
- **Drift status:** `NORMAL`, `WARNING`, `DRIFT`.
- **Policy actions:** `NO_ACTION`, `RECALIBRATE_ONLY`, `REQUEST_LABELS`, `RETRAIN`.
- **Scorer interface (conceptual):** fit on reference data → score(X) where *higher = more unknown/less reliable*; all scorers share this orientation.
- **Detector interface (conceptual):** update(batch features/scores) → signal {score, status}.
- **Metric names:** `tpr_at_fpr_0p1`, `tpr_at_fpr_1`, `roc_auc`, `pr_auc`, `ece`, `brier`, `nll`, `aurc`, `oscr`, `fpr_at_95tpr`, `detection_delay_weeks`, `labels_used`, `cpu_seconds`, `peak_rss_mb`.
- **Group names (explainability):** `byte_hist`, `byte_entropy`, `strings`, `general`, `header`, `section`, `imports`, `exports`, `data_dirs`, `dos_rich`, `authenticode`, `parse_warnings` (to be finalized against the thrember v3 feature layout in Phase 0).

---

## 13. Scope priorities

| Priority | Items |
|---|---|
| **Must** | Phase 0 audit; LightGBM detector; calibration + selective evaluation; ≥3 open-set scorers (MSP/energy + one feature-space); label-free drift + periodic/static baselines; retraining simulator with budgets & label delay; group-level SHAP; protocols P1–P5, P7; minimal FastAPI + Streamlit; README + tests; paper outline |
| **Should** | Family classifier variants; combined trigger policy; validation gate analysis; confirmatory run + challenge set; stability analysis for explanations |
| **Could** | BODMAS/VERA experiments; CADE-style autoencoder baseline; ADAPT-style pseudo-labeling; poisoning stress test; MLP baseline; dashboard polish |
| **Won't** | Raw-file execution, dynamic analysis, GPU models, cloud services, adversarial-attack research |

---

