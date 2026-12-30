# SCM-Toolkit-Planning

Planning and tracking for **SCM-Toolkit**, a supply chain toolkit that grows from the Inventory-Planner and Freight-Planner tools. This repo holds the plan, not the code. The code lives in the `SCM-Toolkit` repo.

## Files
| File | What it is |
|---|---|
| `HANDOVER.md` | Start here. Vision, decisions, working rules, the 6-month pathway, risks. |
| `docs/TASKS.md` | The task board: what is done, in progress, next. Update after every step. |
| `docs/ARCHITECTURE.md` | The approved architecture and folder layout. |
| `docs/DECISIONS.md` | Dated log of decisions and why. |
| `docs/FEEDBACK.md` | Tester feedback, sorted and ranked. |
| `docs/CORRECTIONS.md` | Mistakes found in the build and how they were fixed (kept by the testing chat). |

## How the chats and tools use it
- **Planning chat (mastermind):** reads and updates this repo, gives one step at a time, writes the prompt for Antigravity.
- **Antigravity (builder):** reads `HANDOVER.md` and `docs/TASKS.md`, builds in the `SCM-Toolkit` repo on the `dev` branch.
- **Testing chat:** reads this repo to know what was built and what to test, fixes problems on a `fix/...` branch in `SCM-Toolkit`, logs each fix in `docs/CORRECTIONS.md`.

Reference repos for design and starting code:
- https://github.com/Noob397-038/Inventory-Planner
- https://github.com/Noob397-038/Freight-Planner

Nothing is merged into `main` without Siam's go-ahead. `SCM-Toolkit` is public in Phase 1, so no secrets or real data go in it.
