# SCM-Toolkit-Planning

Planning and tracking for **SCM-Toolkit**, a supply chain toolkit that grows from the Inventory-Planner and Freight-Planner tools. This repo holds the plan, not the code. The code lives in the `SCM-Toolkit` repo.

## Files
| File | What it is |
|---|---|
| `docs/START-HERE.md` | Start here (31 Dec 2026): state, next steps, how Siam works. |
| `docs/TASK-4-SPEC.md` | The current build job in full. |
| `HANDOVER.md` | Older overview: vision, 6-month pathway, risks. Parts about Antigravity and branches are outdated. |
| `docs/TASKS.md` | The task board: what is done, in progress, next. Update after every step. |
| `docs/ARCHITECTURE.md` | The approved architecture and folder layout. |
| `docs/DECISIONS.md` | Dated log of decisions and why. |
| `docs/FEEDBACK.md` | Tester feedback, sorted and ranked. |
| `docs/CORRECTIONS.md` | Mistakes found in the build and how they were fixed (kept by the testing chat). |

## How it is used now
Claude (on Siam's second free account) reads `docs/START-HERE.md`, builds directly on `main` in `SCM-Toolkit`, and updates `docs/TASKS.md` and `docs/DECISIONS.md` after each finished task. Siam reviews the live preview.

Reference repos for design and starting code:
- https://github.com/Noob397-038/Inventory-Planner
- https://github.com/Noob397-038/Freight-Planner

`SCM-Toolkit` is public in Phase 1, so no secrets or real data go in it.
