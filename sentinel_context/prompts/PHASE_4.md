# PHASE 4 — Drift Monitoring (RQ3a)

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `02_RESEARCH.md`, `03_ARCHITECTURE.md`, `04_DATA_AND_EXPERIMENTS.md` (§8.2 P4 especially), `05_ROADMAP_AND_STATE.md` (updated), `06_CONVENTIONS.md`

**Before pasting:** Phase 3 summary and interfaces of `features/groups.py`, `data/stream.py`, `data/splits.py`, the scorer interface, and `eval/metrics.py`.

---

## COPY FROM HERE

```text
You are acting as a senior ML engineer with expertise in distribution-shift detection and streaming change detection. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 4 GOAL: implement layer L6 (drift monitor) — label-free and label-delayed detectors — plus a semi-synthetic drift-injection harness and protocol P4, to answer RQ3a / H3. Dev stream only (weeks 25–52 plus injected scenarios built from weeks 1–52). Weeks >= 53 and the challenge set remain locked.

INPUTS (paste):
<<PASTE: Phase 3 summary (default scorers, thresholds); interfaces of features/groups.py, data/stream.py, data/splits.py, scorer interface, eval/metrics.py>>

DELIVERABLES (complete code, no placeholders):
1. drift/base.py: common detector interface (conceptual contract in 01 §12): update(window or batch) -> DriftSignal{score, status in NORMAL/WARNING/DRIFT, details}; reference-window management (fixed reference, sliding reference, reset-after-retrain); all detectors report their per-check cost.
2. drift/label_free.py:
   - per-feature-group PSI and two-sample KS on top-importance features with Holm correction (document multiple-testing handling and effect-size reporting),
   - classifier two-sample test (small LightGBM domain classifier on a subsample, AUC with permutation/bootstrap-based significance and a fixed CPU budget),
   - MMD with random Fourier features on selected features,
   - score-distribution drift (KS/PSI on detector raw scores and on open-set scores),
   - uncertain-rate monitor (share of samples with REVIEW/UNKNOWN verdict or low selective confidence) with a control-chart rule.
3. drift/label_delayed.py: ADWIN and DDM implemented from scratch (or `river` only if it installs cleanly under the pinned Python and a decision-log entry is added), operating on the error stream when labels arrive with delay L in {0, 2, 4} (use data/stream.py label-delay queue).
4. drift/ground_truth.py: defines 'degradation event' per 04 §8.2 P4 — drop in tpr_at_fpr_1 or ece beyond a pre-registered margin using bootstrap CIs, evaluated with the same delay constraints; write the margin and rule into config and a decision-log entry before any results are viewed.
5. drift/inject.py: semi-synthetic scenarios with known onset: (a) blend later-week samples into the stream at 5/10/25 %, (b) introduce held-out families at 5/10/25 %, (c) feature-group perturbation scenario (e.g., shift of a chosen group's distribution) clearly labeled as synthetic stress, not natural drift. Seeds, manifests, hashes saved.
6. drift/attribution.py: which feature groups drive an alert (per-group PSI/KS contributions), output in the format needed by the dashboard and explainer later.
7. eval/drift_eval.py: detection delay (weeks), false-alarm rate per 52 weeks, AUROC of drift score vs degradation indicator, precision/recall of alerts, per-check cost (CPU-seconds, RSS). Threshold calibration of each detector uses ONLY the first part of the dev stream (e.g., weeks 25–36) as a no-drift-assumed calibration period; document this clearly and test it.
8. scripts/04_run_p4.py (natural drift on the dev stream + injected scenarios, all detectors, multiple seeds where random), scripts/04_plots.py (drift-score timelines with degradation events overlaid, ROC of drift scores, delay-vs-false-alarm trade-off, cost table).
9. docs/phase4_results.md generated from results with an H3 verdict (label-free signals early for covariate shift / late for concept drift? Does combining uncertain-rate with feature drift reduce false alarms?). Must state when natural drift in the dev stream was too weak to conclude anything.
10. tests: each detector fires on an injected obvious shift and stays quiet on i.i.d. resamples (false-alarm rate within a tolerance on synthetic data); Holm correction correctness; ADWIN/DDM against hand-built streams with known change points; reference-window reset logic; injection harness produces exact requested proportions; leakage test that detector thresholds never use weeks outside the calibration period; determinism.

CONSTRAINTS: each drift check must run in seconds on tier D-sized windows on CPU; document window size and sample caps; no new heavy dependencies; never use labels before they arrive in label-free evaluation of 'degradation' decisions.

ACCEPTANCE: all detectors implemented and unit-tested; P4 run on natural + injected scenarios at tier D; delay/false-alarm/AUROC tables and figures generated; H3 verdict with caveats; cost per check recorded.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md (decision-log entries: degradation margin, window sizes, default detectors for the controller, alert thresholds), and list what I must paste for Phase 5.
```
