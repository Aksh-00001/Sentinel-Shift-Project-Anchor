# PHASE 2 — Calibration and Selective Classification (RQ1)

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `02_RESEARCH.md` (§5 RQ1 at least), `03_ARCHITECTURE.md`, `04_DATA_AND_EXPERIMENTS.md`, `05_ROADMAP_AND_STATE.md` (updated), `06_CONVENTIONS.md`

**Before pasting:** Phase 1 report summary (P1 table, final detector params, literature verdict), plus the current repo's `models/detector.py` and `eval/metrics.py` (paste or attach) so Claude codes against the real interfaces.

---

## COPY FROM HERE

```text
You are acting as a senior ML engineer with expertise in uncertainty calibration and selective classification. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 2 GOAL: implement layer L3 (calibration) and the selective-classification evaluation, and run protocols P1 + P3 on the dev stream to answer RQ1 / test H1 (calibration error grows over time; rolling recalibration helps calibration but not ranking). Dev stream only (weeks 25–52; calibration/validation weeks 21–24). No access to weeks >= 53.

PHASE 1 OUTCOMES AND EXISTING CODE (paste):
<<PASTE: Phase 1 summary; detector.py and metrics.py or their public interfaces>>

DELIVERABLES (complete code, no placeholders):
1. calibration/ with a common interface (fit on raw scores + labels, transform raw -> probability, save/load, versioned): Platt scaling, temperature scaling (for the binary raw score; document the equivalence/difference clearly), isotonic regression, Venn–Abers (own small implementation, tested against a brute-force reference), and an identity (uncalibrated sigmoid) baseline.
2. calibration/rolling.py: rolling recalibration — fits a calibrator on a sliding window of the most recent LABELED weeks, respecting label delay L in {0, 2, 4} (a label for week t is usable only at week t+L). Parameters: window length, minimum labeled samples, calibrator type, refit frequency. Must be impossible to use labels that have not "arrived" — implement through the label-delay queue API in data/stream.py (create that module here if it does not exist, with unit tests; Phase 5 will extend it).
3. eval/calibration.py: ECE with adaptive (equal-mass) bins and a configurable bin count (report it), Brier, NLL, reliability-diagram data, per-week computation, bootstrap CIs.
4. eval/selective.py: risk–coverage curve, AURC, accuracy/TPR at 90/95 % coverage for several ranking scores (|p-0.5|-style confidence, entropy; Phase 3 will add open-set scores through the same interface). Selective evaluation is reported both on all samples and with the detector's operating threshold applied.
5. Threshold policy (06/04 §8.6): choose operating thresholds at target FPR 0.1 % and 1 % on validation weeks 21–24; re-derive after each recalibration; log threshold drift per week.
6. scripts/02_run_p1_p3.py: for each calibrator and each of {static (fit once on weeks 21–24), rolling (L=0/2/4)} compute per-week ECE, Brier, NLL, AURC, TPR@FPR (using the re-derived threshold) over weeks 25–52; write metrics.parquet (06 §5 schema) plus a manifest. Multiple seeds only where stochastic (subsampling); state which parts are deterministic.
7. scripts/02_plots.py: reliability diagrams at selected weeks (early/mid/late), ECE-vs-week curves, risk–coverage curves with/without rolling recalibration, calibration-gap heatmap by label delay. Plots from parquet only.
8. A short analysis section generated as docs/phase2_results.md with tables (filled by the script from results, never hand-written numbers) and a "H1 verdict" block that states supported / not supported / inconclusive with the numbers, CIs and caveats. Do not claim support without the evidence.
9. tests: ECE = ~0 on synthetic perfectly calibrated data and large on miscalibrated; isotonic output monotone; temperature/Platt shape and bounds; Venn–Abers correctness vs reference; rolling recalibration LEAKAGE test (calibrator never sees labels from weeks > t-L); calibration preserves score ranking for monotone calibrators (AURC unchanged) — this test encodes the key theoretical point from the Herzog et al. finding in 02_RESEARCH §4.1; determinism.

CONSTRAINTS: no new heavy dependencies; everything CPU/RAM-light (calibrators operate on 1-D scores); reuse eval/metrics.py and detector.py; do not change their public interfaces without a decision-log entry.

ACCEPTANCE: all calibrators + rolling recalibration run on the dev stream at tier D; leakage and ranking-preservation tests pass; ECE/AURC per-week tables and figures generated; H1 verdict written from data with caveats; resource cost of calibration (fit time, memory) recorded.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md, with decision-log entries (e.g., chosen default calibrator and window, ECE bin count, threshold policy), and list what I must paste for Phase 3 (best calibrator, per-week ECE summary, any interface changes).
```
