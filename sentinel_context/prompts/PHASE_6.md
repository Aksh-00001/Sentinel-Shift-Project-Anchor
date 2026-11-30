# PHASE 6 — Explainability (RQ4)

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `02_RESEARCH.md`, `03_ARCHITECTURE.md`, `04_DATA_AND_EXPERIMENTS.md` (P6), `05_ROADMAP_AND_STATE.md` (updated), `06_CONVENTIONS.md`

**Before pasting:** Phase 5 summary, `features/groups.py`, detector/family model interfaces, the registry layout (so stability across model versions can be measured), and `pip show shap lightgbm` output.

---

## COPY FROM HERE

```text
You are acting as a senior ML engineer specializing in model explainability for tree ensembles on security data. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 6 GOAL: implement layer L8 (evidence-based explanations) and run protocol P6 to answer RQ4 / H5. Dev stream only; weeks >= 53 and the challenge set remain locked.

INPUTS (paste):
<<PASTE: Phase 5 summary; features/groups.py; model and registry interfaces; versions of shap and lightgbm>>

IMPORTANT HONESTY RULES: EMBER features are partly hashed (imports, strings, section names, etc.), so per-feature attributions are not human-readable. Explanations are therefore (1) feature-GROUP-level attributions and (2) nearest-neighbor exemplars with their labels/families, plus calibrated confidence and drift attribution. Do not describe these as causal or as 'the reason the malware is malicious'. If shap's TreeExplainer behavior with the installed LightGBM version is uncertain (e.g., output shape/base value for binary vs multiclass), ask me to paste a tiny test output rather than assuming.

DELIVERABLES (complete code, no placeholders):
1. explain/shap_groups.py: TreeSHAP for the detector (and family model where feasible) on a bounded background/sample; aggregation to feature groups (signed sum and sum of absolute values, both documented); per-sample top-k groups with signed contributions; CPU time and memory caps; batch API; additivity check (sum of contributions + base value ≈ raw score within tolerance) available as a runtime assertion in tests.
2. explain/exemplars.py: k nearest training exemplars in a selected-feature (optionally projected) space, returning label, family, week_idx, distance; memory-safe index; document the choice of metric and that distances are on selected features.
3. explain/schema.py: explanation payload matching the `explanation` field in the verdict schema (03 §6.3), with versioning.
4. explain/evaluation.py (P6):
   - deletion/insertion curves by masking feature groups with a documented reference (e.g., training median or benign-reference) and AUC summaries; compare against random-order and global-importance-order baselines;
   - model-randomization sanity check (attributions must change when model weights/labels are randomized);
   - stability: rank correlation (Spearman/Kendall) of group attributions on the same samples across consecutive registered model versions (from Phase 5 registry) and across seeds;
   - runtime: ms per explanation at batch sizes 1 and 100.
5. explain/drift_explain.py (exploratory, label clearly as exploratory): explanation drift — change in mean group attribution between reference and current windows as an auxiliary drift signal, reusing drift/attribution.py outputs; compare with feature-distribution drift attribution.
6. scripts/06_run_p6.py and scripts/06_plots.py (deletion/insertion curves, stability heatmaps, group-attribution summaries for correct vs incorrect predictions, known vs unknown-family samples, per-week mean attribution timeline).
7. docs/phase6_results.md generated from results with an H5 verdict (exploratory; thresholds, if any, set post-hoc and labeled so), plus a limitations paragraph about hashed features and non-causality.
8. tests: SHAP additivity on a small trained model; group map aggregation conserves total contribution; deletion curve on a synthetic model where ground-truth important groups are known ranks them first; randomization sanity test; exemplar search correctness vs brute force; payload schema validation; determinism.

CONSTRAINTS: explanations must work on CPU within a stated latency target (report measured numbers); sample explanation runs on subsamples at tier D; no LLM or external API; no raw-file access.

ACCEPTANCE: explanations generated for detector (and family model if feasible) on dev-stream samples; P6 metrics and figures produced; additivity and sanity tests pass; limitations documented; payload ready for API use.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md (decision-log: group aggregation rule, reference for masking, k for exemplars), and list what I must paste for Phase 7.
```
