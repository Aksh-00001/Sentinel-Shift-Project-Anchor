# 05 — Roadmap, State, Decisions, Risks (LIVING FILE — update every phase)

> Part of the Sentinel-Shift context pack. Section numbers (§) are stable across files — see `00_INDEX.md` for the §→file map. Evidence tags: **[V]** verified via web lookup (re-read before citing), **[M]** from memory (verify in Phase 1), **[E]** estimate (measure in Phase 0).

## 14. Roadmap and status board

Effort in focused person-days **[E]** (map to calendar yourself). Each phase ends with a confirmation gate.

| Phase | Deliverables | Gate to pass | Effort |
|---|---|---|---|
| **R** | Context pack (00–06 + prompts/); decisions D-01…D-08 | User confirms §15 defaults or amends | done |
| **0 Setup & data audit** | env, `thrember` install, Win32 download/vectorize, metadata table, tier subsets, audit report, memory/time benchmark, hardware profile | Family coverage known; tier M trains within RAM; time per LightGBM fit measured | 3–5 |
| **1 Literature log + baseline** | structured literature table (search protocol, inclusion criteria, overlap analysis esp. arXiv 2608.13465); closed-set detector baseline reproducing EMBER2024-style LightGBM | Gap statement (§4.2) re-validated or rewritten | 4–6 |
| **2 Calibration & selective** | calibrators, rolling recalibration, ECE/AURC pipeline, P1 + P3 | RQ1 results on dev stream | 3–5 |
| **3 Family model + open-set** | family classifier, scorers, P2 protocols | RQ2 results on dev stream | 5–7 |
| **4 Drift monitor** | detectors, injection harness, P4 | RQ3a results | 4–6 |
| **5 Retraining controller** | policies, selection, gate, stream simulator, P5 | RQ3b Pareto on dev stream | 5–7 |
| **6 Explainability** | group SHAP, exemplars, P6 | RQ4 results | 3–4 |
| **7 Confirmatory & ablations** | freeze plan, run weeks 53–64 + challenge set, full ablation matrix, resource analysis | Results tables/figures final | 5–8 |
| **8 API + dashboard** | FastAPI, event store, Streamlit | Demo on tier S/D | 3–5 |
| **9 Docs & paper** | README, docs, reproducibility checklist, paper draft | Draft complete | 5–8 |

**Status board** (update every phase; Claude must output the full updated table at each phase end):

| Phase | Status | Date | Notes / measured values |
|---|---|---|---|
| R | complete | 2026-11-30 | context pack v1 |
| 0–9 | not started | — | next: Phase 0 |

---

## 15. Open decisions and decision log

**Open decisions (defaults proposed; user to confirm):**

| ID | Decision | Default |
|---|---|---|
| D-01 | File-type scope | Win32 PE only; others optional later |
| D-02 | Primary tier | D for development, M for headline results |
| D-03 | Family classifier | Top-K LightGBM on selected features; benchmark vs MLP/prototype in Phase 3 |
| D-04 | Label-delay model | Simulate L ∈ {0, 2, 4} weeks |
| D-05 | Dashboard framework | Streamlit |
| D-06 | Python version | 3.11 (verify in Phase 0) |
| D-07 | Secondary dataset | None in MVP; BODMAS as Could-have after Phase 7 |
| D-08 | Raw-file feature extraction in API | Out of MVP (feature-vector input only) |

**Decision log** (append: date — decision — reason):
- 2026-11-30 — Project anchored as an empirical, cost-aware study + toolkit rather than a new-algorithm paper — closest prior art is dense (§4.2).

---

## 16. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Natural drift over 12 test weeks is weak | Retraining gains small; weak RQ3 story | Semi-synthetic injection; dev stream spans 28 weeks; report honestly; choose conclusions the data can support |
| Closest prior art (e.g., arXiv 2608.13465) overlaps C2 | Reduced novelty | Phase 1 deep read; reframe C2 around trigger-signal comparison + cost accounting + label delay; avoid algorithmic claims |
| RAM limits | OOM, slow training | Tiers, memmap, feature selection, LightGBM chunked Dataset construction **[M, verify]** |
| Family label sparsity / long tail | Weak open-set evaluation | Audit; cap K; use natural emergence + synthetic hold-out; merge rare families only if documented |
| Multiclass LightGBM slow | Phase 3 delay | Benchmark early; fallback to MLP/prototype |
| Label noise/lag | Misleading metrics | Report label-source caveat; use delay simulation; challenge-set analysis |
| Poisoning of retraining loop | Security claim hole | Validation gate + threat-model statement |
| Overclaiming interpretability | Reviewer rejection | Group-level + exemplar evidence only; state hashed-feature limitation |
| Scope creep | Unfinished project | §13 priorities; cut from the bottom |
| Test-set leakage | Invalid results | Frozen confirmatory protocol; manifest hashes |

---

## 18. Definition of done (project level)

- Every Must item in §13 implemented, tested (`pytest` green on tier S), and documented.
- All reported results reproducible from one command per experiment with manifests saved.
- Gap statement validated by the Phase 1 literature log.
- Confirmatory results produced once under the frozen plan; negative findings reported.
- README with install, quickstart (tier S), API and dashboard usage, and hardware requirements measured in Phase 0.
