# 02 — Research (feasibility, literature, gap, RQs, threat model, paper outline)

> Part of the Sentinel-Shift context pack. Section numbers (§) are stable across files — see `00_INDEX.md` for the §→file map. Evidence tags: **[V]** verified via web lookup (re-read before citing), **[M]** from memory (verify in Phase 1), **[E]** estimate (measure in Phase 0).

## 3. Feasibility assessment (critical)

**Overall: feasible on a laptop if scoped carefully. Main risks are memory, short temporal horizon, and scope creep.**

| Area | Verdict | Why |
|---|---|---|
| Detection with gradient-boosted trees (LightGBM) | Feasible | Tabular, 2,568 features; LightGBM is the benchmark model of EMBER2024 (14 released LightGBM baselines **[V]**). |
| Data volume | Feasible **only with subsampling + memmap** | Float32 vectors: ~10.3 KB/row. Full EMBER2024 (≈3.24M incl. challenge) ≈ **33 GB** on disk; Win32 train alone (1.56M rows **[V]**) ≈ **16 GB** → does not fit 8–16 GB RAM. Use weekly stratified subsamples (tiers in §7.3). |
| Calibration | Feasible | Cheap post-hoc methods. |
| Open-set family detection | Feasible but **label-limited** | Needs family labels; EMBER2024 supports family tasks **[V]**, but the vectorizer code shows some files have no family label (`-1`) **[V]** → audit coverage in Phase 0. Multiclass LightGBM with many families is slow on CPU **[E]** → cap families or use alternative (§6, D-03). |
| Drift detection | Feasible | Label-free detectors are cheap. **Risk:** EMBER2024 spans only ~64 weeks (52 train / 12 test **[V]**); natural drift may be mild. Mitigate with semi-synthetic drift injection (§8.4) and by reporting honestly if drift is small. |
| Selective retraining | Feasible | Warm-start / windowed LightGBM retrains on subsamples in minutes **[E]**. Must simulate label delay. |
| Explainability | Feasible with limits | TreeSHAP is CPU-friendly **[M]** but EMBER features are partly hashed (imports, strings, etc.) → per-feature explanations are not human-readable. Use **feature-group-level** attribution + exemplar neighbors. Do not oversell "interpretability". |
| API + dashboard | Feasible | FastAPI + Streamlit, low risk, build last. |
| Publishable novelty | **Uncertain** | Closest prior art is dense (§4). Realistic target: workshop / arXiv-level empirical contribution; decide venue after results. |

**Scope guard:** six capabilities × rigorous evaluation is already a lot. Priority tiers are in §13. If time runs out, cut from the bottom (dashboard polish, extra datasets, CADE-style baseline) — never cut the evaluation protocol.

---

## 4. Literature review and research gap

### 4.1 Literature map (to be turned into a formal log in Phase 1)

**Datasets**
| Work | Relevance | Tag |
|---|---|---|
| Joyce et al., *EMBER2024*, KDD 2025 (arXiv 2506.05074) | Primary dataset: ~3.2M files, 6 formats, weekly-ordered, family/behavior labels, evasive "challenge set" (6,315 files) | [V] |
| Anderson & Roth, *EMBER* (2018) | Original PE benchmark; 2,381-dim features; widely used; reported as "too easy" by EMBER2024 authors' discussion | [M] (the "too easy" remark seen in CrowdStrike blog **[V]**) |
| Yang et al., *BODMAS* (2021) | Small timestamped PE dataset with family labels; candidate secondary dataset | [M] verify size/features/license |
| Harang & Rudd, *SOREL-20M* (2020) | 20M samples, weak tags; too large for this project | [M] |
| VERA dataset (HF `agarw347/VERA-Dataset`) | EMBER2024-compatible features, ~38k samples, 600+ families; possible external unseen-family stress set | [V] snippet only — verify provenance/licence before use |

**Temporal evaluation & drift in malware**
| Work | Relevance | Tag |
|---|---|---|
| Pendlebury et al., *TESSERACT* (USENIX Sec 2019) | Time-aware evaluation, spatial/temporal bias | [M] |
| Jordaney et al., *Transcend* (USENIX Sec 2017); Barbero et al., *Transcending Transcend* (arXiv 2010.03856, S&P 2022) | Conformal evaluation to reject drifting samples; formalizes threshold calibration | [V] (Barbero), [M] (Jordaney) |
| Yang et al., *CADE* (USENIX Sec 2021) | Contrastive autoencoder drift detection + explanation, OOD score → labeling | [M]; cited in Herzog et al. [V] |
| Chen, Ding, Wagner, *Continuous learning for Android malware detection* (USENIX Sec 2023) | Active learning + sample selection for continual updating | [M]; cited in Herzog et al. [V] |
| He et al., *Dream* (arXiv 2405.04095, 2025) | Model-sensitive drift detection + explanatory adaptation (Android) | [V] |
| Alam, Piplai, Rastogi, *ADAPT* (arXiv 2507.08597) | Drift-aware pseudo-labeling; also family classification under drift | [V] |
| Molina-Coronado et al., *Efficient Concept Drift Handling for Batch Android Malware Detection Models* (arXiv 2309.09807) | Drift detection + sample selection to keep retraining cheap | [V] |
| *Revisiting Concept Drift in Windows Malware Detection* (arXiv 2407.13918) | CFG-based domain adaptation, minimal-sample adaptation, open-set extension | [V] |
| **arXiv 2608.13465** *Concept Drift Detection and Adaptive Retraining of Malware Classification Models* | **Closest overlap with our "drift-triggered selective retraining"**: compares static vs periodic vs drift-aware retraining with MK-Means / OCSVM / MMD detectors (400 experiments) | [V] snippet only — **read fully in Phase 1; check dataset & claims** |
| Herzog, Eusebi, Cavallaro, *On the Reliability and Stability of Selective Methods in Malware Classification Tasks* (arXiv 2505.22843, v3 Jan 2026) | Selective classification + active learning under drift; calibration does not improve ranking; stability metrics ("Aurora") | [V] |
| Rabanser & Papernot (2025), selective-classification gap | Theory behind ranking quality | [V] via Herzog et al. |

**Open-set / OOD / uncertainty (general ML)**
| Work | Relevance | Tag |
|---|---|---|
| Hendrycks & Gimpel 2017 (MSP baseline); Liu et al. 2020 (energy); Lee et al. 2018 (Mahalanobis); Bendale & Boult 2016 (OpenMax) | Scoring functions to adapt | [M] |
| Vaze et al. 2022, *Open-set recognition: a good closed-set classifier is all you need?* | Motivates H2 (§5) | [M] |
| Ovadia et al. 2019, *Can you trust your model's uncertainty under dataset shift?* | Calibration degrades under shift | [M] |
| Guo et al. 2017 (temperature scaling); Platt; Zadrozny & Elkan (isotonic); Vovk et al. (Venn–Abers) | Post-hoc calibrators | [M] |
| Rabanser et al. 2019, *Failing Loudly* | Label-free shift detection via dimensionality reduction + two-sample tests | [M] |
| Bifet & Gavaldà 2007 (ADWIN); Page–Hinkley; Gama et al. 2004 (DDM) | Streaming change detectors | [M] |
| Lundberg et al. 2020 (TreeSHAP); Ke et al. 2017 (LightGBM) | Explainer / model | [M] |

**Security of the update loop**
- Košťál & Jureček (arXiv 2605.25937, 2026) report that fully mislabelled adversarial samples amounting to just **0.5 %** of training data raised evasion against the retrained family classifier from 26.1 % to 92.8 % **[V]** (different dataset/setup). Motivation for I-7 and a validation gate before deploying retrained models.

### 4.2 Research gap (defensible wording)

> Prior malware work usually studies **one or two** of {calibrated confidence / selective classification, open-set or OOD scoring, label-free drift detection, retraining policy} at a time, mostly on Android or older Windows datasets, and rarely reports compute and memory cost. EMBER2024 (2025) offers a large, weekly-ordered, family-labelled Windows/multi-format benchmark with an evasive challenge set. We are not aware of a study that **jointly** compares these signals *as triggers for retraining decisions on EMBER2024 under explicit CPU, RAM and label budgets* — **to be validated by the Phase 1 systematic search before this sentence is used in any paper.**

**Known overlaps we must respect (cannot claim these as new):** conformal/rejection for drift (Transcend/Transcendent), drift-detect→label→retrain loops (CADE, Chen 2023, Dream), drift-aware retraining vs periodic (arXiv 2608.13465), pseudo-labeling under drift (ADAPT), selective-classification reliability under drift (Herzog et al.).

### 4.3 Candidate contributions (ranked by defensibility)

- **C1 (benchmark protocol):** reproducible temporal + unseen-family + label-delay protocol for EMBER2024, runnable on a laptop (subsampling tiers, memmap).
- **C2 (empirical):** which trigger signal — confidence/selective score, open-set score, label-free feature drift, or a combination — best decides *when to retrain* per unit of label/compute cost.
- **C3 (empirical):** do calibration and uncertainty scores stay reliable across EMBER2024's weeks (an extension of Herzog et al.'s findings to a new dataset/modality), and does rolling recalibration help calibration but not ranking?
- **C4 (artifact):** open-source, CPU-friendly toolkit (library + API + dashboard) with full resource profiling.
- **C5 (optional, only if ablations justify):** a lightweight two-signal trigger policy (e.g., uncertain-rate × feature-drift score) with a validation gate.

**Do NOT claim:** first open-set malware detector; first drift-triggered retraining; first conformal approach; new SOTA on EMBER2024.

---

## 5. Research questions and falsifiable hypotheses

**Core RQs** (carry the paper): RQ2, RQ3. **Supporting:** RQ1, RQ4, RQ5.

| RQ | Question | Hypothesis (pre-register before confirmatory run) | Primary metrics |
|---|---|---|---|
| RQ1 | How do detection performance and calibration of a CPU-trained detector change over weeks, and do post-hoc calibrators and rolling recalibration help? | H1: ECE rises with temporal distance; rolling recalibration reduces ECE/Brier but **does not** improve risk–coverage (AURC) because it preserves ranking. | TPR@FPR 0.1 % / 1 %, PR-AUC, ECE (adaptive bins), Brier, NLL, reliability diagrams, AURC, accuracy@coverage 90/95 % |
| RQ2 | Which scoring signal best separates unseen/drifted malware from known, and how do cheap scores compare with feature-space methods? | H2: open-set quality tracks closed-set accuracy; MSP/energy are competitive; kNN/Mahalanobis gain mainly on families far from known ones. | AUROC, AUPR, FPR@95 % TPR (known vs unknown), OSCR, open-set macro-F1, unknown recall at fixed known-FPR |
| RQ3 | Can label-free drift signals anticipate degradation, and does signal-triggered selective retraining approach periodic retraining at lower cost? | H3: label-free detectors fire early for covariate shift and late for real concept drift; combining uncertain-rate with feature drift lowers false alarms. H4 (target, may fail): drift-triggered retraining reaches within **1 pt** of periodic-weekly mean TPR@1 %FPR with ≤ **40 %** of the retrains and ≤ **X %** of the labels (X set after Phase 2). | Detection delay, false-alarm rate, AUROC of drift score vs degradation indicator; cumulative TPR@1 %FPR over weeks; #retrains; labels used; CPU-seconds; peak RSS |
| RQ4 | Are group-level explanations faithful and stable across time and retrains? | H5 (exploratory): top feature-group attributions are stable across consecutive model versions (rank correlation reported; threshold set post-hoc and labelled exploratory). | Deletion/insertion fidelity, rank correlation across versions, randomization sanity check, ms/explanation |
| RQ5 | What is the accuracy–resource Pareto frontier on commodity CPU? | H6: most of the achievable performance comes from a small fraction of data/features/trees. | TPR@1 %FPR vs train-time, RAM, model size, p50/p95 latency |

---

## 10. Threat model and ethics

- **In scope:** natural concept drift, unseen families, evasive samples from the EMBER2024 challenge set, label noise, **poisoning of the retraining loop** (validation gate + optional small poisoning stress test — Could-have; motivated by Košťał & Jureček **[V]**).
- **Out of scope (state explicitly):** adaptive white-box feature-space evasion attacks, problem-space (binary-level) attacks, dynamic analysis, packed-binary unpacking.
- **Ethics:** no malware binaries handled or distributed; features only; respect dataset licences; discuss dual-use (a drift-aware detector reveals which drift signals trigger retraining — low risk, but note it).

---

## 17. Paper outline (target: workshop / arXiv-level; venue chosen after results)

1. Abstract. 2. Introduction (problem, gap, contributions C1–C4). 3. Related work (§4.1 groups). 4. Problem formulation & threat model. 5. Sentinel-Shift design (§6). 6. Experimental setup (datasets, tiers, splits, baselines, metrics, hardware). 7. Results: RQ1 calibration/selective; RQ2 open-set; RQ3 drift & retraining Pareto; RQ4 explanations; RQ5 resources. 8. Ablations. 9. Discussion (what did *not* work, limits of hashed features, label noise, short horizon). 10. Ethics & limitations. 11. Conclusion. Appendix: reproducibility checklist, hyperparameters, full tables.

---

