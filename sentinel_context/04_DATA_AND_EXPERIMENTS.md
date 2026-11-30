# 04 — Data and Experiments (datasets, tiers, splits, protocols, metrics, stats)

> Part of the Sentinel-Shift context pack. Section numbers (§) are stable across files — see `00_INDEX.md` for the §→file map. Evidence tags: **[V]** verified via web lookup (re-read before citing), **[M]** from memory (verify in Phase 1), **[E]** estimate (measure in Phase 0).

## 7. Datasets and data pipeline

### 7.1 Selection

- **Primary:** EMBER2024 (Apache-2.0 per HF README **[V]**). Dates: first seen on VirusTotal 2023-09-24 → 2024-12-14; exactly 50,500 files per week; first 52 weeks = train (2,626,000), last 12 = test (606,000) **[V]**. File types per week: Win32 30,000, Win64 10,000, .NET 5,000, APK 4,000, PDF 1,000, ELF 500 **[V]**. Challenge set: 6,315 malicious files that initially evaded ~70 AV engines **[V]**. Tooling: `thrember` package (pip install from GitHub), HF-hosted data, download supports `file_type` and `split` filters, vectorization to `.dat` memmaps, label types include `family` **[V]**.
- **Main working subset:** **Win32 PE only** (largest, most homogeneous). Other formats = optional extension.
- **Secondary (Could-have):** BODMAS for external validity **[M]**; VERA for an extra unseen-family/ransomware stress set **[V-snippet]**. Cross-dataset use requires same feature version; BODMAS uses EMBER v1/v2 features (2,381) **[M]**, so it is **not** directly compatible with v3 models — treat as separate experiment.
- **Rejected:** SOREL-20M (size), raw-binary datasets (violates I-1/I-2), sandbox/dynamic datasets.

### 7.2 Known data caveats (audit in Phase 0)

1. Labels are derived from VirusTotal AV consensus → label noise and lag; challenge set shows detection can change after 30 days **[V]**.
2. Family labels missing for part of the malware (`-1` in vectorizer **[V]**); family distribution is long-tailed → report coverage, family counts, first-seen week per family.
3. Class prior in the dataset is unlikely to match real-world prevalence → emphasize TPR at low FPR; report PR-AUC with a prevalence caveat.
4. Only ~64 weeks → limited drift horizon; weekly sampling is fixed (50,500/week) so volume drift is absent.
5. Hashed feature groups limit human interpretability (§3).

### 7.3 Subsampling tiers (float32, 2,568 dims ≈ 10.3 KB/row)

| Tier | Win32 rows/week | Train rows (52 wk) | Train RAM | Use |
|---|---|---|---|---|
| S (smoke) | 1,000 | 52,000 | ~0.5 GB | unit/integration tests, CI-like checks |
| D (dev) | 5,000 | 260,000 | ~2.7 GB | development, tuning, most ablations |
| M (main) | 10,000 | 520,000 | ~5.3 GB | headline results (16 GB machine; 8 GB needs memmap/chunked Dataset or feature selection) |
| F (full Win32) | 30,000 | 1,560,000 | ~16 GB | optional, only if hardware allows |

Rules: stratified by (week × label), seeded, manifest of selected row IDs saved; same row IDs reused across experiments within a tier. Feature selection (e.g., top ~800–1,000 by gain from a first model) is an allowed, *documented* efficiency step (and an RQ5 ablation). All RAM numbers above are arithmetic on dtype size **[E]**; measure real peak RSS in Phase 0.

### 7.4 Pipeline stages

1. **Acquire** (`thrember.download_dataset` with Win32 filter) → 2. **Vectorize** to memmap `.dat` (X float32, y) → 3. **Index** (week id, file type, label, family, family_confidence, sha256 hash) in a Parquet metadata table → 4. **Subsample** per tier → 5. **Split** into streams (§8.1) → 6. **Audit report** (class balance per week, family coverage, feature sparsity, duplicate hashes, NaN/Inf) → 7. **Freeze manifest** (file list hashes + versions).

---

## 8. Experimental methodology

### 8.1 Data splits (anti-leakage design)

| Stream | Weeks | Use |
|---|---|---|
| Initial train | 1–20 | first deployed model |
| Calibration/val | 21–24 | calibrators, thresholds (FPR operating points) |
| **Dev deployment stream** | 25–52 | design & tune drift detectors, scorers, retrain policies (simulated weekly deployment) |
| **Confirmatory** | official test 53–64 (+ challenge set) | **frozen policy**, run once, models trained on weeks 1–52 per protocol; analysis plan frozen first |

Additional rule: a held-out *tuning-free* check — report results with default hyperparameters as well as tuned ones.

### 8.2 Protocols

- **P1 Closed-set temporal:** train → predict each later week; per-week curves of metrics (§5 RQ1). Baseline: EMBER2024 benchmark LightGBM setup for sanity check **[V]**.
- **P2 Unseen-family (open-set):**
  - (a) *Natural emergence:* families whose first appearance is after a cutoff week are "unknown" until seen.
  - (b) *Synthetic hold-out:* hold out K families (size-stratified; ≥5 random seeds/folds), train without them, test with knowns + held-out. Report mean ± std across folds.
  - Pipeline stage evaluated on **malicious-predicted** samples; also report end-to-end (benign misrouted).
- **P3 Calibration & selective classification:** per-week ECE/Brier/NLL; risk–coverage curves; both with and without rolling recalibration; calibrators fit on past labeled data only.
- **P4 Drift detection:**
  - *Natural:* ground-truth "degradation event" = drop in TPR@1 %FPR (or ECE) beyond a pre-defined margin using bootstrap CI, with label delay respected.
  - *Semi-synthetic injection:* blend later-week samples or held-out families at controlled proportions (e.g., 5/10/25 %) into the stream to get known-onset ground truth.
  - Report detection delay, false-alarm rate per 52 weeks, AUROC (drift score vs degradation), cost per check.
- **P5 Retraining policies × budgets:**
  - Policies: static; periodic (weekly, 4-weekly); recalibrate-only; drift-triggered (each signal alone and combined); uncertainty-driven active learning at label budgets (e.g., 0.5 %, 1 %, 5 % of weekly volume); oracle (retrain weekly with all labels) as upper bound.
  - Label delay L ∈ {0, 2, 4} weeks (VT-style lag).
  - Candidates: sliding-window full retrain, warm-start continuation, recalibrate-only.
  - Output: performance-vs-cost Pareto (labels, CPU-seconds, retrains).
- **P6 Explainability:** deletion/insertion curves on group-level attributions; model-randomization sanity check; stability across model versions; explanation-drift as an auxiliary drift signal (exploratory).
- **P7 Resource profiling:** train time vs rows/features/trees; inference latency (single, batch 1k); peak RSS; model size; scorer/drift-check cost. Hardware profile (CPU model, cores, RAM, OS, library versions) stored with every result.

### 8.3 Baselines (must include)

Static model; periodic retraining; MSP-only rejection; conformal-style nonconformity rejection (re-implemented simply); single-signal drift triggers; random sample selection. Optional: CADE-style autoencoder drift/OOD, ADAPT-style pseudo-labeling.

### 8.4 Metrics (fixed names — see §12)

Detection: TPR@FPR=0.1 %, 1 %; ROC-AUC; PR-AUC (prevalence caveat); F1 at validated threshold.
Calibration: ECE (adaptive bins, report bin count), Brier, NLL.
Selective: AURC, accuracy/TPR at 90/95 % coverage.
Open-set: AUROC, AUPR, FPR@95TPR, OSCR, open-set macro-F1.
Drift: delay, false alarms, AUROC vs degradation.
Retraining: cumulative (area under weekly TPR@1 %FPR curve), #retrains, labels used, CPU-seconds, peak RSS.
Explainability: deletion AUC, insertion AUC, rank correlation, ms/explanation.

### 8.5 Statistics

≥5 seeds for anything stochastic (subsampling, model init, family hold-out); report mean ± std and bootstrap CIs; **block bootstrap** over weeks (temporal autocorrelation); paired Wilcoxon across weeks/folds with Holm correction for multiple comparisons; effect sizes, not only p-values. Report negative results.

### 8.6 Threshold policy

Operating thresholds chosen on validation for target FPR (benign-heavy side); re-derived after every recalibration/retrain; threshold-drift itself logged.

### 8.7 Ablation matrix (minimum)

| Ablation | Question |
|---|---|
| −calibration / −rolling recalibration | RQ1 |
| scorer swap (MSP, energy, kNN, Mahalanobis, conformal) | RQ2 |
| −open-set stage | does UNKNOWN_FAMILY routing add value? |
| −drift trigger (periodic only) / single-signal vs combined | RQ3 |
| sample selection (random/uncertainty/+diversity) | RQ3 |
| −validation gate | does gate prevent regressions? |
| feature selection on/off; subsampling tier | RQ5 |
| model class swap (LGBM vs LR vs RF vs MLP) | necessity of model choice |
| warm-start vs full retrain | cost/benefit |

---

