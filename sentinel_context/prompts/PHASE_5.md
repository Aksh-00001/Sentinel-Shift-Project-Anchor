# PHASE 5 — Selective Retraining Controller (RQ3b)

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `02_RESEARCH.md`, `03_ARCHITECTURE.md` (§6.4 especially), `04_DATA_AND_EXPERIMENTS.md` (P5), `05_ROADMAP_AND_STATE.md` (updated), `06_CONVENTIONS.md`

**Before pasting:** Phase 4 summary and public interfaces of detector/family models, calibrators, scorers, drift detectors, `data/stream.py`, `triage/verdict.py`.

---

## COPY FROM HERE

```text
You are acting as a senior ML systems engineer and security researcher. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 5 GOAL: implement layer L7 (retrain controller: policies, sample selection, validation gate, model registry), the weekly stream simulator with label delay and budgets, and run protocol P5 on the dev stream to answer RQ3b / H4. Dev stream only (weeks 25–52); weeks >= 53 and the challenge set remain locked.

INPUTS (paste):
<<PASTE: Phase 4 summary (default detectors/thresholds); interfaces of existing modules>>

DELIVERABLES (complete code, no placeholders):
1. data/stream.py (extend): weekly batch simulator that yields (week_idx, features, ground-truth labels HIDDEN until arrival) with label-delay queue (L in {0, 2, 4}) and a label-budget accountant (labels requested per week, total, remaining). Labels become visible to the controller only through the queue.
2. retrain/state.py: controller state (current model version, last retrain week, drift status history, budgets used, labeled pool, canary set definition).
3. retrain/policies.py: policy interface returning one of NO_ACTION | RECALIBRATE_ONLY | REQUEST_LABELS(n, strategy) | RETRAIN(candidate_type) with reason codes (03 §6.4). Implement: static; periodic (weekly, 4-weekly); recalibrate-only; drift-triggered with each signal alone (feature drift, score drift, uncertain-rate, label-delayed error) and a combined policy; uncertainty-driven active learning at label budgets 0.5/1/5 % of weekly volume; oracle (weekly retrain with all labels) as upper bound. Policy hyperparameters come from config; no tuning on anything but the dev stream.
4. retrain/selection.py: sample selection strategies — random, uncertainty, uncertainty + diversity (cluster/k-center on selected features, with a CPU/RAM cap).
5. retrain/candidates.py: candidate update methods — (a) sliding-window full retrain, (b) LightGBM warm-start continuation (verify the installed LightGBM's init_model/continued-training behavior; ask me to paste version/doc if unsure), (c) frozen model + recalibration only. After any retrain: recalibrate, re-derive thresholds, refit scorers' reference data, reset drift reference window.
6. retrain/gate.py: validation gate — candidate must not regress vs the current model on a canary/holdout (tpr_at_fpr_1 and ece, margins in config, with bootstrap CIs); otherwise ROLLBACK. Log the decision. The canary must be built only from labels that have arrived.
7. retrain/registry.py: versioned model store (directory per version with model files, calibrator, scorer references, thresholds, config hash, training-data manifest hash, metrics at deployment, parent version); rollback support; size accounting.
8. retrain/controller.py: orchestrates a weekly cycle (score -> triage -> drift update -> policy decision -> label requests -> candidate training -> gate -> deploy/rollback) and writes the event log (06 §5) with reasons.
9. retrain/cost.py: per-week accounting of CPU-seconds (process time), wall time, peak RSS, labels used, number of retrains, model size.
10. scripts/05_run_p5.py: grid over policies x label budgets x label delay x candidate type x seeds, resumable (skip finished runs by manifest), CPU-budgeted (config caps on number of concurrent runs and total runtime; print an estimated runtime before starting using the Phase 0 benchmark). scripts/05_plots.py: cumulative tpr_at_fpr_1 over weeks per policy, performance-vs-cost Pareto (labels, CPU-seconds, retrains), gate decisions timeline, retrain timeline vs drift alerts.
11. Optional (only if I say so later): a tiny poisoning stress test hook that flips labels of a fraction of requested samples and shows whether the gate catches the regression. Provide the interface but do not run it by default.
12. docs/phase5_results.md generated from results with an H4 verdict against the pre-registered target in 02_RESEARCH §5 (within 1 point of periodic-weekly mean tpr_at_fpr_1 at <= 40 % of retrains; fill the label-fraction X from Phase 2/4 findings and record it as a decision-log entry BEFORE looking at P5 results). Report negative results honestly.
13. tests: label-delay queue correctness (no early visibility); budget accountant never exceeded; policy decision tables on synthetic states; gate rolls back a deliberately worse candidate and accepts a better one; registry round trip and rollback; controller determinism (same seed -> same event log); leakage test that nothing from the future (including canary and labeled pool) is used at decision time; cost accounting sanity.

CONSTRAINTS: whole grid must be runnable on tier D within a few hours on the stated hardware (state the expected runtime and how to reduce it); incremental/warm-start retrains must be capped by config; no new heavy dependencies; every action logged with reason codes.

ACCEPTANCE: simulator, controller and all policies run end-to-end on tier D across the dev stream; P5 grid produces Pareto figures and tables; H4 verdict with CIs; gate and registry tests pass; leakage tests pass; costs recorded.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md (decision-log: pre-registered H4 numbers, default policy, gate margins), and list what I must paste for Phase 6.
```
