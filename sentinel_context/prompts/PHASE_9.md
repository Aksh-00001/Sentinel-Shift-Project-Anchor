# PHASE 9 — Documentation, Reproducibility, Paper Draft

**Attach:** all of `00`–`06`, with `05_ROADMAP_AND_STATE.md` fully updated; plus `docs/literature_log.md`, `docs/analysis_plan.md`, and `results/final/` tables (paste or attach).

**Before pasting:** final verdict table (H1–H6), the final repo tree, `pytest` + coverage output, and the Phase 0 hardware profile.

---

## COPY FROM HERE

```text
You are acting as a senior researcher and technical writer. I attached the Sentinel-Shift context pack, the literature log, the frozen analysis plan and the final results. Follow 00_INDEX.md §5 and the response format in 06_CONVENTIONS.md §7.

PHASE 9 GOAL: produce the documentation, reproducibility package and paper draft. Every claim must be traceable to a stored result or a verified citation. No new experiments in this phase.

INPUTS (paste):
<<PASTE: verdict table; results/final tables; repo tree; pytest + coverage output; hardware profile; literature_log verification status summary>>

DELIVERABLES:
1. README.md: project summary (honest scope), architecture diagram (Mermaid), hardware requirements (measured), installation (exact commands, Python version, pinned deps), quickstart on tier S with synthetic data (no download needed), data download + vectorization instructions for EMBER2024 Win32, how to run each phase/protocol, how to start the API and dashboard, results overview with links to tables, limitations, ethics and safety statement (no malware execution; feature vectors only), citation info, licence notes for dataset and code.
2. docs/: architecture.md (layers, contracts, verdict schema), protocol.md (splits, protocols, metrics, statistics), reproducibility.md (seeds, manifests, how to regenerate every table/figure with a single command per artifact, expected runtimes, known nondeterminism), api.md update, threat_model.md (in/out of scope, poisoning surface and the gate, privacy of stored events), results_summary.md generated from results/final.
3. Reproducibility package: Makefile targets (setup, test, lint, tiers, audit, phase runs, report, serve, dashboard), a `make reproduce-dev` target that regenerates dev-stream results at tier S/D, requirements lock, a `reproducibility_checklist.md` (data versions and hashes, code commit, config hashes, hardware, runtime, resource use, randomness handling, what could not be reproduced).
4. Claims audit (docs/claims_audit.md): a table mapping every claim you intend to make in the paper to (a) the result artifact (file, metric, run_id) or (b) the verified citation. Anything without evidence is moved to a 'not claimed' list. Re-check novelty language against docs/literature_log.md; remove 'first', 'novel', 'state-of-the-art' unless supported.
5. paper/ — a draft following 02_RESEARCH §17: abstract, introduction (problem, gap, contributions as finally narrowed), related work (only verified citations; unverified items listed in a TODO file, never invented), problem formulation and threat model, Sentinel-Shift design, experimental setup, results organized by RQ with the confirmatory vs exploratory split preserved, ablations, resource analysis, discussion (negative and inconclusive results stated plainly), limitations (short horizon, label noise from AV consensus, hashed features, no adaptive-attack evaluation, single dataset family), ethics, conclusion; LaTeX or Markdown (state which), references.bib containing ONLY entries marked verified in the literature log; figure/table inclusion by file path from results/final.
6. Venue advice: an honest assessment of where this fits (workshop/arXiv/journal), what reviewers will likely challenge, and a short list of optional extra experiments that would most strengthen the paper (without doing them now).
7. Final quality pass: run-through list of tests to execute, coverage gaps (target >= 80 % on core modules), lint status, dead code, TODOs, and a release checklist (tag, archive, licence file, data-use statement).

CONSTRAINTS: numbers in text must come from results/final through generated snippets or be copied verbatim with their source path; never round in a way that changes conclusions; never present exploratory findings as confirmatory; do not invent citations or numbers — if a reference is unverified, say so and leave a TODO.

ACCEPTANCE: README commands reproduce tier S quickstart on a clean environment; claims audit complete with no unsupported claim in the paper draft; references.bib contains only verified entries; reproducibility checklist filled; paper draft complete with confirmatory/exploratory labels.

AT THE END: print the final 05_ROADMAP_AND_STATE.md (all phases marked, definition-of-done checklist ticked or with explicit gaps), and a prioritized list of remaining risks/gaps.
```
