# nfl-rules-test: branch guide
Written 2026-12-26 against `claude/gracious-ptolemy-iu9b1z` at `5a29a99` (2026-10-23). 1 branch read. Branches move; check the sha.

This file lives on its own branch, `docs/branch-guide`. No other branch was changed to write it, and nothing in the repository was run.

## In short
This repo is a study, not a program. It reads the 2026 NFL rulebook the way you would audit a large codebase, looking for legal exploits and for places where the rules contradict themselves. There is only one branch, `claude/gracious-ptolemy-iu9b1z`, which is the default. The work is finished in its own terms: a ranked final report, a short article draft and all working papers. Start with `nfl-loophole-hunt/FINAL_REPORT.md`.

## The main branch
Everything is in `nfl-loophole-hunt/`.

| File | What it holds |
| --- | --- |
| `FINAL_REPORT.md` | The result: ranked findings, how sure each one is, ideas that failed, method and limits |
| `BUG_REPORT_DRAFT.md` | A shorter piece for other readers, "Three Bugs in the 2026 NFL Rulebook's Kickoff Code" |
| `candidates.md` | All 118 ideas with the rules involved, a verdict and the reason |
| `system_map.md` | How the parts of the rulebook depend on each other, with the weak seams marked |
| `rules_index.md` | One line for each section of the rulebook |
| `notes/reading_notes.md` | Raw notes from the first reading |
| `sources.md` | Where every text came from, what could not be obtained, and the web sources used |
| `rules_text/` | The rulebook text, one file per rule |
| `source/` | The rulebook PDF and plain-text versions of it |

### How the work was done
1. Read the whole rulebook and map how its parts interact.
2. List ideas: 82 game exploits (Track A) and 36 rulebook defects (Track B).
3. Try to kill each idea with the full text, its notes, the officials' discretion clauses and web sources.
4. Write up the survivors.
5. Attack the finalists once more and lower the confidence where the objection was fair.

Rule references use the rulebook's own form, so `6-1-2` means Rule 6, Section 1, Article 2. "2MW" is the two-minute warning.

### What it found
- **Track A, exploits:** nine write-ups survived. The report also lists 43 tactics that are already known and 27 ideas that failed.
- **Track B, defects:** 36, of which three are rated strong.

| Finding | In one sentence |
| --- | --- |
| Kickoff spot creep | Penalties move only the kicker, so two carried-over fouls could put the kicker in front of their own team |
| Is an onside kick a "kickoff"? | The definitions overlap, and an overtime result could turn on which one wins |
| Ball at rest in the end zone | Three rules give three different answers for the same dead ball |
| Encroachment timeout | Late in the fourth quarter a trailing defence can stop the clock with a deliberate 5-yard foul |
| False-start timeout | A trailing offence can do much the same with a deliberate false start |

Suggested rule wording for the three strong defects is in `BUG_REPORT_DRAFT.md`.

### State and limits
- The report is complete. The article is marked "Draft for circulation".
- **The NFL's Official Casebook could not be obtained.** Every "survives" verdict means that the printed rulebook allows it. An unpublished ruling may already say otherwise.
- Many web sources were checked only through search-result snippets, because pages would not load. `sources.md` says so.
- Confidence scores (1 to 10) are the author's estimates. The expected-value figures for the overtime onside kick are labelled as assumptions, not modelled from play data.
- The findings are about the 2026 text. Check them again after any rule change.

There is nothing to build, run or test.

## Worth a look
- The repo has no README at its top level, so a visitor lands on a bare folder. Moving this section there would fix it.
- The repo name says "test" but it holds a finished study.
