# PHASE 3 — Family Classifier and Open-Set Detection (RQ2)

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `02_RESEARCH.md`, `03_ARCHITECTURE.md`, `04_DATA_AND_EXPERIMENTS.md`, `05_ROADMAP_AND_STATE.md` (updated), `06_CONVENTIONS.md`

**Before pasting:** Phase 2 summary, the Phase 0 audit's family-coverage numbers, and the public interfaces of `models/detector.py`, `calibration/`, `eval/metrics.py`, `eval/selective.py`.

---

## COPY FROM HERE

```text
You are acting as a senior ML researcher specializing in open-set recognition and OOD detection for tabular security data. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 3 GOAL: implement the closed-set family classifier (L2), the pluggable open-set / uncertainty scorers (L4), the triage verdict logic (L5), and run protocol P2 (natural emergence + synthetic family hold-out) on the dev stream to answer RQ2 / H2. Dev stream only; weeks >= 53 and the challenge set remain locked.

INPUTS (paste):
<<PASTE: Phase 2 summary; Phase 0 audit family-coverage numbers (families with enough samples, share of malicious rows lacking a family); interfaces of existing modules>>

STEP 1 — BENCHMARK BEFORE COMMITTING (decision D-03)
Implement and time, at tier D on the same rows: (a) LightGBM multiclass on top-K families using feature selection (importance-based, ~800–1,000 features, selection done only on initial-train weeks), (b) a small CPU MLP (sklearn or PyTorch-CPU only if already allowed in 03 §9; otherwise sklearn), (c) a prototype/kNN classifier on a projected feature space. Report fit time, peak RSS, closed-set macro-F1 and accuracy on validation weeks. Recommend one default with reasoning and write it as a decision-log entry. K is set from the audit (document the cutoff rule; the 'other/rare' handling must be explicit and never silently merge classes).

DELIVERABLES (complete code, no placeholders):
1. features/selection.py: importance-based feature selection (fit only on allowed weeks, saved index list with hash), reused by scorers.
2. models/family.py: chosen family classifier wrapper (fit/predict_proba/predict_raw logits/save/load/versioned), trained only on malicious rows with a family label.
3. openset/ with ONE common scorer interface (fit on reference data -> score(X) where HIGHER = more unknown/less reliable; 03 §12) implementing: MSP (1 - max prob), entropy, energy (from raw logits), Mahalanobis (class-conditional means, shared covariance with Ledoit–Wolf shrinkage, on selected features), kNN distance (random-projected selected features; use sklearn or a CPU-only index; document memory), conformal nonconformity score with calibration split. Optional isolation-forest scorer. Each scorer reports fit time, score time per 1k samples, memory.
4. data/holdout.py: generators for (a) natural emergence — families whose first appearance in the (dev) timeline is after a cutoff week are 'unknown' until introduced; (b) synthetic hold-out — K_holdout families, size-stratified, >= 5 seeds/folds; save family lists and hashes as manifests. Training must exclude held-out families entirely.
5. eval/openset.py: AUROC, AUPR, FPR@95TPR (known vs unknown), OSCR, open-set macro-F1 with an explicit unknown class, unknown recall at fixed known-FPR; mean ± std across folds; bootstrap CIs where appropriate. Names per 01 §12.
6. triage/verdict.py (L5): produces the verdict schema from 03 §6.3 given calibrated p_malware, family probs, unknown score and thresholds. Thresholds: operating point for UNKNOWN_FAMILY chosen on validation known-only data at a stated known-TPR (e.g., 95 %); REVIEW rule from Phase 2 selective confidence. Provide a clear, tested decision table. Reason codes included.
7. scripts/03_family_benchmark.py (Step 1), scripts/03_run_p2.py (both protocols, all scorers, all folds), scripts/03_plots.py (ROC/PR curves, score distributions known vs unknown, scorer comparison vs closed-set accuracy to examine H2, cost table).
8. docs/phase3_results.md generated from results with an H2 verdict (supported / not / inconclusive) including whether open-set quality tracks closed-set accuracy, and where feature-space scorers help. No hand-typed numbers.
9. tests: scorer orientation test (higher = more unknown) on synthetic Gaussians; each scorer deterministic under seed; Mahalanobis recovers known means; conformal coverage property on exchangeable synthetic data; hold-out generators never leak held-out families into training; verdict decision-table tests including edge cases (benign predicted, low confidence, high unknown score); OSCR/AUROC hand-computed checks.

CONSTRAINTS: CPU/RAM limits from the context pack; no new heavy dependencies without a decision-log entry; evaluation of unknown detection is on malicious-predicted samples, but also report end-to-end (benign misrouted) as a separate row; keep tied results for tied scores handled and documented.

ACCEPTANCE: Step-1 benchmark table and decision recorded; >= 3 scorers (MSP/energy + at least one feature-space) evaluated on both P2 protocols at tier D (tier M if hardware allows); H2 verdict with evidence; verdict-table tests pass; no leakage of held-out families; costs recorded.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md (decision-log entries: family model, K rule, default scorer(s), thresholds), and list what I must paste for Phase 4.
```
