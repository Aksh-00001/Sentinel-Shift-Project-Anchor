# PHASE 7 — Confirmatory Run, Ablations, Statistics, Resource Analysis

**Attach:** all of `00`–`06`, with `05_ROADMAP_AND_STATE.md` fully updated (it must contain every decision from Phases 1–6).

**Before pasting:** the decision-log from `05`, list of default components/hyperparameters chosen so far, and the interfaces of the controller, scorers, drift detectors, explainer and `eval/`.

**Two-step phase.** Step A (analysis plan + code, no confirmatory run yet) -> you review and commit -> Step B (the single confirmatory execution). Use the second prompt block only after Step A is committed.

---

## STEP A — COPY FROM HERE

```text
You are acting as a senior ML researcher focused on rigorous evaluation. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 7 (STEP A) GOAL: freeze the analysis plan and build all code for the confirmatory run, the full ablation matrix, statistics and resource analysis — WITHOUT executing anything on official test weeks 53–64 or the challenge set. All development/testing of this code uses the dev stream and synthetic data.

INPUTS (paste):
<<PASTE: decision-log from 05; chosen defaults per component; interfaces; the H1–H6 hypotheses as currently worded; any narrowed contributions from Phase 1>>

DELIVERABLES (complete code, no placeholders):
1. docs/analysis_plan.md: the pre-registered plan — for each RQ/hypothesis: exact protocol, methods compared, metrics (names per 01 §12), data splits, seeds, decision thresholds, statistical tests, what counts as supported / not supported / inconclusive, and the list of reported-but-exploratory analyses. Include the default-hyperparameter vs tuned reporting rule (04 §8.1). No result numbers.
2. scripts/07_freeze_plan.py: computes SHA-256 of docs/analysis_plan.md, the resolved configs, data manifests, code commit and package versions, and writes results/confirmatory.lock containing those hashes + timestamp. It refuses to run if the git tree is dirty (unless an explicit, logged override flag is used).
3. data/splits.py update: confirmatory data access requires confirmatory=True AND a lock file whose hashes still match the current plan/config/code (otherwise ConfirmatoryAccessError). Tests prove: unlocked access fails; modified plan after locking fails; correct lock passes (on synthetic data).
4. scripts/07_run_confirmatory.py: trains on weeks 1–52 per protocol, runs frozen policies through weeks 53–64 (each policy/baseline), evaluates the challenge set separately, all protocols P1–P5 and P6 where specified, seeds as planned; writes metrics.parquet + manifests; refuses to run a second time unless results/confirmatory.done is absent (write that file at completion; keep a logged override for crashes that preserves partial outputs).
5. experiments/ablations.yaml and scripts/07_run_ablations.py: the ablation matrix from 04 §8.7 executed on the dev stream (and referenced in the confirmatory plan only where pre-registered): calibration on/off and rolling on/off; scorer swap; open-set stage on/off; drift trigger single vs combined vs periodic; selection strategies; gate on/off; feature selection and tier; model class swap; warm-start vs full retrain. Resumable, CPU-budgeted, runtime estimate printed first.
6. eval/stats.py: block bootstrap over weeks (block length rule documented), paired Wilcoxon across weeks/folds with Holm correction, effect sizes, bootstrap CIs; a unified comparison function used by all tables; tests on synthetic data with known effects and known nulls.
7. eval/resources.py + scripts/07_resource_analysis.py (P7): train time vs rows/features/trees; inference latency (single, batch 1k; p50/p95); peak RSS; model/registry size; per-component cost (scorers, drift checks, explanation); accuracy–resource Pareto frontier; hardware profile included in outputs.
8. scripts/07_make_report.py: builds ALL final tables and figures from parquet (never hand-typed numbers) into results/final/, with a LaTeX-friendly table export and PNG/PDF figures named by run_id; includes the H-verdict table that fills supported / not supported / inconclusive strictly from the pre-registered rules in analysis_plan.md.
9. tests: lock mechanism, stats functions, report generator on synthetic results, ablation runner determinism and resumability.

CONSTRAINTS: no confirmatory execution in this step; everything must run on synthetic data in tests; document expected total runtime of Step B and how to shrink it.

ACCEPTANCE: analysis plan written and self-consistent with 02_RESEARCH §5 and 04 §8; freeze script and lock-enforcing access tested; ablation and resource scripts run on the dev stream at tier D; report generator works on dev results; all tests pass.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md, and give me a checklist for the freeze (what to review in the plan, what to commit, the exact commands for Step B).
```

---

## STEP B — COPY FROM HERE (only after Step A is reviewed and committed)

```text
Step A is committed. I reviewed docs/analysis_plan.md and I am freezing it. Please give me, in order: (1) the exact commands to run the freeze script, the confirmatory run, the ablations (if not finished), the resource analysis and the report generator; (2) a monitoring checklist (what to watch for: RAM, runtime, crashes) and how to resume safely after a crash without violating the plan; (3) a template to paste back the confirmatory outputs. Do NOT change code or the plan. After I paste the outputs, you will (a) fill in the verdict table strictly from the pre-registered rules, (b) separate confirmatory from exploratory findings, (c) list negative or inconclusive results plainly, and (d) update 05_ROADMAP_AND_STATE.md.
```
