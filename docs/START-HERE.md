# Start here (for a new Claude chat on the build account)

Written 31 Dec 2026. Siam moved the build from Google Antigravity (its free quota ran out, reset more than 6 days away) to Claude on a second free account. This file replaces the older "Antigravity" and "Claude project" parts of `HANDOVER.md`. If they disagree, this file and `DECISIONS.md` win.

## What this is
SCM-Toolkit: a supply chain toolkit (launcher page with a card per tool), growing from two earlier tools, Inventory-Planner and Freight-Planner. Siam (Syed Hasibul Alam Siam, SCM graduate, Army IBA Sylhet) is building it for jobs (MT/MTO in Bangladesh) and a German Master's application with an SCM + AI focus. 6 months of development, fully free, web first, then Windows and Android wrappers. Phase 1 has no accounts, no server, no hosting talk. Do not bring up hosting or databases; Siam raises them himself later.

## Repos (GitHub user Noob397-038)
- `SCM-Toolkit` (PUBLIC in Phase 1): the code. Live preview: https://noob397-038.github.io/SCM-Toolkit/
- `SCM-Toolkit-Planning` (PRIVATE): this repo. Task board `docs/TASKS.md`, decisions `docs/DECISIONS.md`, architecture `docs/ARCHITECTURE.md`, current job `docs/TASK-4-SPEC.md`.
Only work with these two repos. Never read or mention his other repos.

## State on 31 Dec 2026
- Done and on branch `dev` of SCM-Toolkit (commit `70f898a` or later): app shell (css tokens/base/components, launcher, tool registry `js/core/tools.js`, single storage module `js/core/storage.js`), shared modules `steps.js`, `csv.js`, `url-state.js`, the EOQ Calculator (`tools/eoq`), 55 passing tests, `reference/` copies of the two planners, `AGENTS.md`, `CLAUDE.md`.
- `main` of SCM-Toolkit is still the old placeholder (commit `f0ebdc3`). `dev` is a straight descendant of it.
- Antigravity left unfinished, unpushed work on Siam's computer. Ignore it. Redo Task 4 from `docs/TASK-4-SPEC.md`.

## Step 0 (before any build work)
1. Siam relaxes the GitHub rule on `main` (he does the clicks): Settings > Rules > the ruleset for `main`: remove "Require a pull request before merging"; keep block force pushes and restrict deletions.
2. Make `main` equal `dev` with a fast-forward: `git fetch origin && git push origin origin/dev:main` (no force). If it is refused, stop and tell Siam what the error says.
3. Siam sets Settings > Pages > Branch to `main`. Check the live preview still loads.
4. Work on `main` from now on (small commits, tests pass before every push). `dev` is retired; Siam deletes it himself when he wants.

## Next job
Task 4: follow `docs/TASK-4-SPEC.md` completely (F0 to F9). Then update `docs/TASKS.md` and `docs/DECISIONS.md`. After that, Siam reviews; then delete `reference/` and the identity test. Later tasks are on the board (Task 6: demand forecasting, landed cost, supplier scorecard; and so on).

## How Siam likes to work
- He likes big runs with many numbered subtasks (Task 1, Subtask 1.1), whether he is present or not. Finish a task before starting the next.
- Replies: point by point, one line each, short summary at the end. No padding, no over-praise, plain hyphen never the long dash. Be honest, including about what you could not check. If unsure, check the files or ask one short question; do not assume.
- Change only what he asks. "Tell me first" means show the text before editing.
- Say the tools are "designed by Siam, built with AI assistance (Claude)". Examples are sample data; freight rates are illustrative. Never commit secrets, keys or real client data. Anything involving OceanBlu, Blu AOS or client data needs Sikhon's OK before it goes public.
- No licence file for now. English only in Phase 1. App name stays SCM-Toolkit.
- Review your own work before reporting: run `npm test`, run the pages in a browser (Playwright with Chrome works), compare with the references, then report.
- If you cannot push (no GitHub write access in this chat), say so at once and give Siam the exact commands instead.
