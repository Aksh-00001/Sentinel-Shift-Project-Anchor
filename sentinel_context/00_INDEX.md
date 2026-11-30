# 00 — Sentinel-Shift Context Pack: Index and How to Use

**Project:** Sentinel-Shift — a resource-efficient, confidence-aware, open-set and concept-drift-aware malware detection system (CPU-only, EMBER2024, no malware execution).

**Why this pack exists:** to stop "context rot". Every phase is run in a fresh chat with only the files it needs, and ends with an updated `05_ROADMAP_AND_STATE.md` that you save back into the repo.

---

## 1. File map

| File | What it holds | Sections (§) | Changes? |
|---|---|---|---|
| `00_INDEX.md` | this file | — | rarely |
| `01_PROJECT_BRIEF.md` | goal, invariants (I-1…I-7), glossary & fixed names, scope priorities | §1, §2, §12, §13 | rarely |
| `02_RESEARCH.md` | feasibility, literature, research gap, RQs/hypotheses, threat model, paper outline | §3, §4, §5, §10, §17 | Phase 1 updates §4 |
| `03_ARCHITECTURE.md` | layers, components, verdict schema, retrain logic, tech stack, repo layout | §6, §9, §11 | only via decision log |
| `04_DATA_AND_EXPERIMENTS.md` | dataset, tiers, splits, protocols P1–P7, metrics, stats, ablations | §7, §8 | only via decision log |
| `05_ROADMAP_AND_STATE.md` | **living**: roadmap, status board, open decisions, decision log, risks, definition of done | §14, §15, §16, §18 | **every phase** |
| `06_CONVENTIONS.md` | coding standards, result schemas, test rules, required response format | — | rarely |
| `prompts/PHASE_0.md … PHASE_9.md` | copy-paste prompt per phase | — | no |

Evidence tags: **[V]** verified via web lookup, **[M]** from memory (verify in Phase 1), **[E]** estimate (measure in Phase 0).

---

## 2. The phase loop (do this every phase)

1. **Open a new chat.** Attach the files listed under "Attach" at the top of that phase's prompt file (always `01`, `05`, `06`, plus the ones named).
2. **Paste the prompt** (the block under "COPY FROM HERE"). Replace any `<<PLACEHOLDER>>` with your real output (e.g., pasted `help(thrember)` text, previous phase results).
3. **Claude answers** in the fixed format from `06_CONVENTIONS.md §7`. If the answer is cut off or very long, reply `continue` — Claude must resume at the next file, not restart.
4. **Create the files, run the commands, run the tests.** Paste any failures/outputs back into the same chat using the *Report-back template* (§3 below). Iterate until the acceptance checklist passes.
5. **Save the updated `05_ROADMAP_AND_STATE.md`** that Claude prints at the end (replace the old file). Commit with tag `phase-N`.
6. Only then start the next phase in a **new chat**.

If a phase misbehaves for more than ~3 fix rounds, stop and ask Claude: "Summarize what is broken, the root cause hypotheses, and the smallest change to test each" before more code is written.

---

## 3. Report-back template (paste after running a phase)

```
PHASE <N> REPORT
Commands run: <list>
Result: <all passed / failures>
Test output (tail): <paste>
Key outputs (tables / numbers printed): <paste>
Hardware: <CPU, cores, RAM, OS, Python version>
Anything surprising: <free text>
Request: <fix failures | proceed to acceptance check | adjust X>
```

---

## 4. Context-refresh prompt (use in any chat that feels off-track)

```
You are working on Sentinel-Shift. I attached the context pack. Before doing anything:
1. Summarize in <=10 lines: the goal, the 7 invariants, and the current phase from 05_ROADMAP_AND_STATE.md.
2. List any contradiction you see between the attached files and my request.
3. Wait for my go-ahead.
```

---

## 5. Standing rules for Claude (apply to every phase prompt)

1. **One phase at a time.** Do not write code for any other phase. Do not start the next phase until the user says "confirmed".
2. **No novelty inflation.** Never write "first", "novel", "state-of-the-art" in code comments, docs or paper text unless the literature log (Phase 1) supports it.
3. **Never execute malware.** Inputs are pre-extracted feature vectors only (I-1).
4. **No invented APIs.** If a library/dataset API is not certain (especially `thrember`, `shap`, `lightgbm` version-specific behavior), ask the user to paste `help()`/README/version output before coding against it. Never guess function signatures or column names.
5. **Fixed names.** Use the names in `01_PROJECT_BRIEF.md §12`. Do not rename modules, config keys, metrics or verdicts without a decision-log entry.
6. **Test-set discipline (I-6).** Official test weeks 53–64 and the challenge set are untouched until Phase 7's confirmatory run. Code must make accidental access hard (see Phase 0 / Phase 7 prompts).
7. **Simplest thing that answers the RQ.** Every added component needs an ablation entry (§8.7).
8. **Report negative results and deviations.** If something in the design does not work, say so and propose a decision-log entry rather than silently changing it.
9. **Mark estimates.** Anything not measured is labelled "expected", never presented as a result.
10. **End every phase** with: acceptance checklist, deviations/assumptions, the full updated `05_ROADMAP_AND_STATE.md`, and "what I need from you for the next phase".
