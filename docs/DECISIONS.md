# Decision log

Newest at the bottom. Format: date, decision, reason.

- 2026-12-30: Build a broad supply chain toolkit that grows from Inventory-Planner and Freight-Planner. Reason: two working tools already exist; students and small teams are the first users.
- 2026-12-30: 6 months of development, fully free, one tier. Free and premium limits are decided at the end from real usage. Reason: avoid payment and account work before the tools are proven.
- 2026-12-30: Web app first (installable), then Windows and Android wrappers around the same code. Reason: one codebase, testers can open a link on day one.
- 2026-12-30: Launcher home page: a card per tool, grouped by area. Reason: one registry file per tool keeps tools independent.
- 2026-12-30: Phase 1 has no accounts, no server and no online storage. All saving goes through one storage module. Reason: keeps the build simple and leaves room to change later.
- 2026-12-30: Two repos: `SCM-Toolkit-Planning` (private) and `SCM-Toolkit` (public during Phase 1, so GitHub Pages preview is free; revisit before Phase 2). Branches in the code repo: `main` (approved only), `dev` (Antigravity), `fix/...` (testing chat). Reason: no copy-and-merge between repos.
- 2026-12-30: Design and starting code follow Inventory-Planner and Freight-Planner. Port with identical results first, then extend. Reason: tested code and a consistent look.
- 2026-12-30: Describe the tools as designed by Siam and built with AI assistance. Reason: honesty.
- 2026-12-30: Code repo stays public in Phase 1: no secrets, sample data only, no licence file until decided in Task 1. GitHub Pages deploys from `dev` for previews. Reason: free preview of the pages while building.
- 2026-12-30: App name stays "SCM-Toolkit" for now; a brand name can be chosen before real testers. Repos keep their names.
- 2026-12-30: No licence file for now (all rights reserved). Revisit before the end of Phase 1.
- 2026-12-30: English only in Phase 1. Tool text is kept in one place per tool so Bangla can be added later.
- 2026-12-30: No fixed weekly hours. Siam works when free. The plan is task-based; the month labels are a guide, not deadlines. The second planning chat (in the Claude project) was dropped; this chat is the mastermind.
- 2026-12-30: Architecture approved (launcher + one folder per tool + shared core: registry, storage, steps, design). Details in docs/ARCHITECTURE.md.
- 2026-12-30: Working folder is `F:\SCM Toolkit`. Antigravity settings: permission preset Request Review, Plan Review Policy Request Review. Free-plan models seen: Gemini Helium High and Gemini Hydrogen Medium. Light checks use Hydrogen Medium in Fast mode; build tasks use Helium High in Planning mode. Reason: save the quota for real work.
- 2026-12-31: Task 5 (steps panel) and the EOQ Calculator were built before Task 4. Reason: Antigravity cannot read other repos, so Task 4 needed the planner sources copied into the code repo first.
- 2026-12-31: Temporary `reference/` folder in SCM-Toolkit holds copies of the two planners (own code). Deleted after Task 4 is reviewed. Reason: lets the agent port with identical results without access to other repos.
- 2026-12-31: Planner port keeps their existing rendering code (innerHTML with the esc helper) and their own CSV/hash code, to keep results identical. Hardening and use of the shared csv/url-state modules is a later task.
- 2026-12-31: Siam wants every Antigravity prompt to be a big multi-subtask run, whether he is present or not. Quality gate stays: Claude reviews pushed code before anything goes to `main`.
- 2026-12-31: Antigravity free quota ran out (reset more than 6 days away). Build moves to Claude on a second free account with GitHub connected. Antigravity may return later; the same `AGENTS.md` applies.
- 2026-12-31: No branch workflow while Claude builds. Work directly on `main`, one commit per finished subtask, tests pass before every push. `dev` is retired. Siam removes "require a pull request" from the `main` rule (keeps no force-push and no deletion) and sets Pages to deploy from `main`. Reason: the branch and pull request steps only slowed a single builder down.
- 2026-12-31: Antigravity's unfinished, unpushed Task 4 work is ignored. Task 4 restarts from the `reference/` copies using `docs/TASK-4-SPEC.md`.
- 2026-12-31: `main` ruleset checked and working (restrict deletions, block force pushes, no pull request needed). `main` fast-forwarded to `dev` (`70f898a`); Pages deploys from `main`.
- 2026-12-31 / 2027-01-01: Claude on the second account built Task 4 but its container cannot push to GitHub (and its connector is read-only), so it handed over a git bundle. Claude (mastermind chat) reviewed it (tests, byte comparison, diffs, browser check at 1280px and 360px) and pushed it to `main`. Rule for future runs: the build chat commits locally and gives a bundle; the review chat checks and pushes.
- 2027-01-01: Task 4 review found the ported pages still linked to the old standalone sites and said "MIT licence". Fixed in `280e806`: links point to the toolkit's own pages, the MIT claim is removed (the toolkit has no licence yet).
- 2027-01-01: Planning repo is public for now at Siam's choice (he will say before making it private). The build chat keeps local copies of the docs; any doc change reaches it inside a prompt or as an attached file.
- 2027-01-02: Task 6 was built in the mastermind chat, not on the second account, because this chat can review, test in a browser and push in one place. The second account is on hold.
- 2027-01-02: New tools share `js/core/tool-page.js` (form, results, working, CSV, print, link) and `css/tool-page.css`. The EOQ Calculator keeps its own page code for now (later refactor). Landed cost charges duty on CIF and VAT on CIF plus duties, with a "VAT recoverable" option. Forecasting compares four methods on the same past periods and marks the lowest MAD as best. Scorecard weights are relative, scale 5 or 10, up to 6 criteria and 5 suppliers.
- 2027-01-02: Found in the browser check: the shared engine passed an encoded string to writeHash (which takes an object), so share links had no hash. Fixed and covered by a test. Lesson: always load the page in a browser; unit tests alone missed it.
