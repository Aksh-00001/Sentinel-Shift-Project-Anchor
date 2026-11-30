# PHASE 0 — Setup, Data Acquisition, Audit, Benchmark

**Attach:** `00_INDEX.md`, `01_PROJECT_BRIEF.md`, `03_ARCHITECTURE.md`, `04_DATA_AND_EXPERIMENTS.md`, `05_ROADMAP_AND_STATE.md`, `06_CONVENTIONS.md`

**Before pasting, collect from your machine** (paste results into the placeholders):
- `python --version`, OS, CPU model, core count, RAM, free disk
- After `pip install` of thrember from its GitHub repo: `pip show thrember` and `python -c "import thrember; help(thrember)"`
- The README section of the EMBER2024 GitHub repo that describes download/vectorize/read functions
- One raw record from the downloaded JSONL (keys only is fine) — you can do this after the first download and re-run the prompt part 2

---

## COPY FROM HERE

```text
You are acting as a senior ML engineer and security researcher. I attached the Sentinel-Shift context pack. Follow 00_INDEX.md §5 standing rules and the response format in 06_CONVENTIONS.md §7.

PHASE 0 GOAL: set up the project skeleton and data layer, acquire/vectorize the Win32 subset of EMBER2024, audit it, build the subsampling tiers, and benchmark CPU time/RAM. This phase implements layers L0 and L1 only (03_ARCHITECTURE §6) plus utilities. No models beyond a benchmark LightGBM fit.

MY ENVIRONMENT:
<<PASTE: python version, OS, CPU, cores, RAM, free disk>>

THRember / EMBER2024 INFO (do NOT guess APIs; use only what is pasted):
<<PASTE: pip show thrember; help(thrember) output; README download/vectorize/read section>>

RAW RECORD KEYS (if available, else write "not yet"):
<<PASTE or "not yet">>

If any information needed to code against thrember or the metadata columns (week index source, family, family_confidence, label, file_type, hashes) is missing, STOP after the "Assumptions & questions" section and tell me exactly what command output to paste. Do not invent column names.

DELIVERABLES (complete code, no placeholders):
1. Repo skeleton exactly as 03_ARCHITECTURE §11, with pyproject.toml/requirements.txt (pin versions after I report), Makefile (targets: setup, test, audit, tiers, benchmark, lint), .gitignore (data and heavy results excluded), configs/ with data.yaml (tiers S/D/M/F, rows per week, seed, chunk size, SENTINEL_DATA_DIR usage).
2. utils/: config (pydantic), seeding, logging, profiling (wall, CPU time, peak RSS via psutil), hardware_profile, manifest writer (06_CONVENTIONS §5).
3. data/acquire.py: wrapper around thrember download restricted to Win32 (train, test, challenge only if I choose; default: download train+test files but the loader must enforce I-6 guard). Print expected download size before starting if obtainable; otherwise ask for confirmation.
4. data/vectorize.py: wrapper around thrember vectorization (binary label + family label) producing memmaps; resumable; verifies shapes (2,568 dims) and file sizes.
5. data/metadata.py: build a Parquet metadata table (row_id, week_idx 1–64, label, family, family_confidence, file_type, sha256 if present, split flag) aligned with the memmap row order. week_idx derivation must be explicit and documented; if it cannot be derived from available fields, ask me.
6. data/splits.py: the ONLY place defining initial/calibration/dev-stream/confirmatory splits (04 §8.1) and the ConfirmatoryAccessError guard (06 §3).
7. data/subsample.py: stratified (week x label) seeded subsampling for tiers S/D/M/F, saving row-id manifests with hashes; identical row ids reused across experiments.
8. features/groups.py: feature-group index map (names in 01 §12) derived from the pasted thrember feature layout; unit-tested to cover all 2,568 indices exactly once. If the layout was not pasted, ask for it.
9. scripts/00_audit.py -> docs/audit/audit_report.md + audit.json: class balance per week; per-week row counts; family coverage (share of malicious rows with a family, count of families, size distribution, first-seen week per family, families with < N samples); family_confidence distribution; NaN/Inf and constant-feature counts; feature sparsity per group; duplicate sha256 within and across splits; train/test overlap check.
10. scripts/00_benchmark.py -> results/phase0/benchmark.parquet + markdown table: LightGBM binary fit (fixed small param set from config, N trees from config) at tiers S, D, M: wall time, CPU time, peak RSS, model size; plus prediction latency on 1 and 1,000 rows. Must skip tiers that would exceed a configured RAM ceiling and say so.
11. tests/: synthetic EMBER-like fixture generator (2,568 dims, weeks, labels, families); unit tests for groups coverage, splits (no overlap, correct week ranges, guard raises), subsampling (stratification, determinism, manifest hash), profiling, config validation. Integration test of the pipeline on tier-S-shaped synthetic data. No network in tests.

CONSTRAINTS: memmap/chunked access only; float32; no full-matrix loads; library code logs via logging; the confirmatory weeks (53–64) and challenge set must be unreachable without the lock file.

ACCEPTANCE (map to 05 §14 Phase 0 gate): audit report generated; family coverage known and summarized in 5 bullet points; tiers S/D built with manifests; benchmark table produced with measured time/RAM; all tests pass; guard test proves test weeks are blocked.

AT THE END: print the full updated 05_ROADMAP_AND_STATE.md with Phase 0 status "code delivered — awaiting report", leave "measured values" cells to be filled after my report, add decision-log entries for anything you decided (e.g., Python version, week_idx derivation, K for families). Then list exactly what I must paste for Phase 1 (audit summary, benchmark table, any warnings).
```
