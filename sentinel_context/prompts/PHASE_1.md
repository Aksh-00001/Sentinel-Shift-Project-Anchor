# PHASE 1 — Literature Log, Gap Validation, Baseline Detector

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `02_RESEARCH.md`, `03_ARCHITECTURE.md`, `04_DATA_AND_EXPERIMENTS.md`, `05_ROADMAP_AND_STATE.md` (updated after Phase 0), `06_CONVENTIONS.md`

**Tip:** use a chat with web search enabled for the literature part. If search is unavailable, the prompt makes Claude produce a verification worklist instead of claims.

**Before pasting:** Phase 0 audit summary + benchmark table (from your Phase 0 report).

---

## COPY FROM HERE

```text
You are acting as a senior ML security researcher and engineer. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 1 GOAL: (A) validate or rewrite the research-gap statement (02_RESEARCH §4.2) through a structured literature log, and (B) deliver the closed-set baseline detector and the metric library that every later phase reuses. Work on the dev stream only (weeks 1–52). Do NOT touch weeks 53–64 or the challenge set.

PHASE 0 OUTCOMES (paste):
<<PASTE: audit summary (family coverage, class balance, anomalies) and benchmark table (time/RAM per tier)>>

PART A — LITERATURE LOG (documentation, no code)
1. If you have web search: run a systematic search and record the protocol (queries, sources: arXiv, USENIX Security, IEEE S&P, ACM CCS, AISec, DLSP, KDD, plus Google Scholar; date range 2017–today; inclusion/exclusion criteria). If you do NOT have web search, say so and produce a verification worklist only: every paper in 02_RESEARCH §4.1 tagged [M] with what must be checked. Never fabricate citations, venues, numbers or arXiv ids.
2. Create docs/literature_log.md with a table: id, full citation, venue/year, verified (Y/N and how), dataset(s), task, which of {calibration, selective classification, open-set/OOD, label-free drift detection, retraining policy, explainability, resource accounting} it covers, label-delay handling (Y/N), reports CPU/RAM cost (Y/N), overlap with contributions C1–C5.
3. Read in full (or flag as unread) these must-checks: arXiv 2608.13465 (drift-aware retraining), arXiv 2505.22843 (selective methods stability), Transcend/Transcendent, CADE, Chen et al. 2023, Dream, ADAPT, EMBER2024 paper (dataset facts used in 04 §7).
4. Build an overlap matrix (papers x capabilities) and a short verdict: is the gap in 02_RESEARCH §4.2 still defensible? Provide a rewritten gap statement, narrowed contributions C1–C5 (drop any that are already done by others), and any hypotheses in §5 that should change. Put changes as decision-log entries, not silent edits. State clearly what remains unverified.

PART B — BASELINE DETECTOR AND METRICS (code; layers L2 partial, eval)
Implement, with tests:
1. eval/metrics.py: tpr_at_fpr (0.1% and 1%, with a documented tie/interpolation rule), roc_auc, pr_auc (document prevalence caveat), f1 at a validated threshold, threshold-at-target-FPR chooser; bootstrap CIs and block-bootstrap over weeks (needed later). Metric names exactly as 01 §12.
2. models/detector.py: LightGBM binary detector wrapper — fit(X, y, params, seed), predict_raw (raw score), save/load with versioned metadata; deterministic settings per 06 §3; memory-safe training (use LightGBM's chunked/Sequence dataset construction if supported by the installed version — ask me to paste `lightgbm.__version__` and the relevant docs if unsure).
3. models/baselines.py: logistic regression (standardized, on selected features) as the floor; optional RandomForest/ExtraTrees limited by a RAM guard. No MLP yet.
4. Hyperparameter search for the LightGBM detector: small, budgeted (random search, fixed number of trials, early stopping on weeks 21–24), run at tier D; log all trials; also keep a "defaults-only" configuration for the tuning-free report (04 §8.1).
5. scripts/01_train_baseline.py: train on weeks 1–20 (initial train), evaluate P1 on weeks 25–52 per week (the dev deployment stream; weeks 21–24 are validation only), write metrics.parquet in the schema of 06 §5, per-week curves of tpr_at_fpr_0p1/1, roc_auc, pr_auc; any sanity check must use only weeks 21–24 as validation (never weeks 53–64).
6. scripts/01_plot_p1.py: plots from parquet only.
7. tests: metric correctness on hand-computed cases, bootstrap determinism, detector determinism (same seed -> same raw scores), save/load round trip, guard test that weeks >= 53 are inaccessible.

ACCEPTANCE: literature_log.md exists with verification status per entry and an explicit gap verdict; baseline trains within the RAM ceiling at tier D (and M if hardware allows); P1 per-week curves produced for the dev stream; tuning log saved; tests pass; no access to weeks >= 53.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md (status, decision-log entries for gap verdict and any narrowed contributions, measured values to fill), and tell me what to paste for Phase 2 (P1 table summary, final detector params, literature verdict).
```
