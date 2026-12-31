> **Update, 31 Dec 2026:** the parts of this file about Antigravity, the Claude project, the planning chat and branch rules are out of date. Read `docs/START-HERE.md` first, then `docs/DECISIONS.md`.

# SCM App - Total Handover and Pathway

Written 30 Dec 2026 at the end of a very long chat. This file is the first file of the new project. It replaces the earlier `SCM-App-Project-Brief.md`.

## 0. Read this first (for the new chat)

You are the **mastermind** for this project. Siam (Syed Hasibul Alam Siam) builds the app in **Google Antigravity** using its free-tier models. You plan, review and guide. You do not build the whole thing in this chat.

How the loop works:
1. You give Siam **one step**: a short plan plus one ready-to-paste prompt for Antigravity.
2. Siam pastes it into Antigravity, runs it, and brings back the output (the agent's summary, the diff, test results, screenshots).
3. You review it honestly, say what is wrong, then give the next step.

Rules for you:
- One step per reply. Wait for his output. Do not assume: ask one question or ask him to check a file.
- Track work as numbered tasks and subtasks (Task 1, Subtask 1.1 ...). Finish a task before starting the next. Independent tasks may be given side by side.
- Replies point by point, one line each, a short summary at the end. No padding, no over-praise. Plain hyphen, never the long dash.
- Change only what he asks. When he says "tell me first", show the proposed text before anything is edited.
- Be honest when something is a bad idea or the agent's output is weak. Siam wants a mastermind, not a yes-machine.
- Nothing is pushed, published or sent to testers without his explicit go-ahead.

**This project also contains the previous chat** (the long GitHub, portfolio, planners, LinkedIn banner and Warehouse_V1 chat). Retrieve details from it when needed, especially:
- The Inventory-Planner and Freight-Planner design, formulas and test numbers.
- The design palette and fonts.
- How repos were published (fast-forward, no force-push without his OK).
- The honesty rules for describing AI-assisted work.
If something is not in this file and matters, search that chat first, then ask Siam. Do not guess.

## 1. Who Siam is (only what matters here)
- Supply Chain Management graduate, Army IBA Sylhet (AIBA), minor in MIS. CSCMP certified. Timezone Asia/Dhaka.
- Co-founder and Head of AI and Automation at OceanBlu Digital Ltd. Hands-on with procurement, operations and automation (n8n).
- Targets: MT/MTO roles in Bangladesh and a German Master's in AI-driven supply chain. The app is also a portfolio piece for both.
- GitHub: Noob397-038. Portfolio: https://noob397-038.github.io/Hasibul_Alam_Siam/
- Limited time: job search and applications run in parallel. Keep scope realistic.

## 2. Vision
One professional supply chain app that grows from calculators into a broad toolkit.
- **Audience 1, students:** a study helper that shows the working (formula, inputs, steps, answer, what it means), not only the answer.
- **Audience 2, organisations:** small teams planning daily work. This is the later stage, not the start.
- Siam's juniors, faculty and department at AIBA will test it and give feedback.
- **During the 6 months of development everything is free, one tier, no payments, no accounts.** Free and premium tiers are decided only after testing is done, using real usage numbers.

## 3. What already exists
Both are public, MIT-licensed, plain HTML, CSS and JS modules, no framework, no build step, no tracking, run in the browser.

**Inventory-Planner** - https://github.com/Noob397-038/Inventory-Planner (live: https://noob397-038.github.io/Inventory-Planner/)
- EOQ `Q = sqrt(2DS/H)`; safety stock `SS = z*sqrt(L*sd^2 + d^2*sL^2)` (z from an inverse normal); reorder point `R = d*L + SS`; fill rate `1 - sigma*G(z)/Q`; all-units price breaks; ABC (A while cumulative value before the item is under 80%, B under 95%, else C).
- 18 tests. Default example: EOQ 537, reorder point 497, safety stock 37, yearly cost $302,868. Price-break example saves $18,195 a year.

**Freight-Planner** - https://github.com/Noob397-038/Freight-Planner (live: https://noob397-038.github.io/Freight-Planner/)
- Air (`max(kg, CBM*167) * rate`), LCL, FCL with container count and the cheapest mix of 20 ft, 40 ft and 40 ft HC; cost of money in transit; CO2; Incoterms responsibility table (EXW, FCA, FOB, CIF, DAP, DDP).
- 18 tests. Default example: cheapest FCL mix 1x40 ft + 1x20 ft at $4,100. Rates are illustrative, not market prices.

**Shared structure:** calculations are pure functions in `js/calc.js`, tested with `node --test tests/*.test.js` (`npm test`). State is shareable through the URL hash. CSV export and print. Self-hosted fonts (Anton, Cormorant Garamond, DM Sans).

**Look:** paper `#F3EEE4`, paper-2 `#EAE3D5`, card `#FBF8F2`, ink `#141312`, ink-2 `#4F4A43`, terracotta `#B4451F`, teal `#2F5560`, ochre `#8C6A24`.

**Reference rule (decided 30 Dec 2026):** SCM-Toolkit follows the design sense of Inventory-Planner and Freight-Planner: same palette, same fonts, same card and result layout, same calm professional look. Those two repos are the reference for look, structure and code style. Start from their code (it is Siam's own, MIT) instead of redesigning. Clone them when working on design or on porting a tool. Port first with identical results (their tests must still pass), then make each tool more advanced inside SCM-Toolkit (for example multi-item plans, saved scenarios, more detail in the working shown).

Other public repos (for context, not part of the app): the portfolio site, profile README, Blu AOS showcase, Collectra and Pathan websites, MCP-Gemini, Warehouse_V1 (sample-data dashboard prototype).

## 4. Decisions made
- 6 months of development, about Jan to Jun 2027. Free during development. Tiers decided at the end.
- Platforms: **web first (confirmed by Siam on 30 Dec 2026)**. One web app codebase, installable as a PWA, then wrapped for Windows (Tauri) and Android (Capacitor). Testers open a link on day one.
- **Home page is a launcher:** the first page lists all tools as cards, grouped by area (Inventory, Logistics, Procurement, Planning, KPIs, Study). Click a card to open the tool. Each tool is its own folder and page, added through a tool registry, so a new tool does not touch the others. Cards can carry a tag such as New or Beta, and there is a search box once there are more than about 8 tools.
- **Two repos (Siam's idea, 30 Dec 2026):**
  1. Planning repo (the mastermind's record): handover file, task board in markdown, decision log, feedback log, test results. Private is fine. The planning chat reads and updates it so details survive between chats. It is the single source of truth; do not keep a second copy of the plan elsewhere.
  2. Code repo (the app): what Antigravity builds. A third chat can clone it, run the tests, and fix Antigravity's mistakes on a branch. Nothing is pushed to `main` without Siam's go-ahead.
  Working names: `SCM-Toolkit-Planning` (private) and `SCM-Toolkit` (**public during Phase 1**, Siam's choice on 30 Dec 2026, so the free GitHub Pages preview works and he can see the pages while building). Rename when the app name is chosen; GitHub redirects the old name. The two existing planner repos stay public and MIT.
  Because the code repo is public: never commit secrets, keys, real client data or personal data; use sample data only; keep the planning files in the private planning repo. With no licence file, others can read the code but have no right to reuse it; decide the licence deliberately in Task 1. Revisit public or private before Phase 2. Set GitHub Pages to deploy from the `dev` branch during Phase 1 so Antigravity's work can be previewed, and move it to `main` when there are real testers.
- **Scope of Phase 1 (the long phase):** build all the tools and the shell with no accounts, no server and no online storage. Hosting, online accounts and databases are Phase 2. They are deliberately out of scope now. Siam will raise them himself when Phase 1 is done. Do not plan or propose them before then.
- **One design rule that keeps Phase 2 easy:** all saving and loading goes through one small storage module (device storage for now), so where data lives can change later without touching the tools.
- Lean for the architecture (the mastermind decides in Task 1): plain ES modules, no framework, a small shared shell plus a tool registry file; add a build tool only if it is clearly needed. Weak free-tier models handle plain JavaScript far better than a heavy framework.
- Build tool: Google Antigravity with free-tier models. This chat is the mastermind and reviewer.
- No user accounts and no server during development. Work is saved on the user's device and can be exported and imported as a file. No cost and no student data to look after.
- Honesty: describe the tools as designed by Siam and built with AI assistance. Never claim the code was hand-written.
- Example data is sample data, not real company data. Freight rates are illustrative.
- Do not use OceanBlu client data, client names or Blu AOS internals in the app. Anything touching OceanBlu needs Sikhon's (CEO) OK first.

## 5. Pathway (6 months)
This whole pathway is Phase 1. Phase 1 is long and has a lot of work in it. Each month is a set of numbered tasks. Detail the subtasks only when the month starts.

**Month 1 (Jan 2027): foundation and own testing**
- Task 1: Decide the architecture. Confirm web-first with Windows and Android wrappers. Choose app name, repo name, licence.
- Task 2: Set up the Antigravity workspace: the new repo, a rules file (see section 6), the test command, the folder layout.
- Task 3: Build the app shell: a launcher home page with a card for every tool, design system from the planners, a tool registry so a new tool is one folder, and the single storage module for saving and loading.
- Task 4: Move Inventory-Planner and Freight-Planner into the shell without changing their results (their tests must still pass).
- Task 5: Add a shared "show the working" panel: formula, inputs, steps, answer. Start with EOQ.
- Task 6: Add 2 or 3 new tools: demand forecasting, landed cost, supplier scorecard.
- Task 7: First Windows build (Tauri). Siam tests it himself for 2 weeks and keeps a bug list.

**Month 2 (Feb): first real users**
- Task 8: Add a visible version number and an in-app feedback link (a simple form).
- Task 9: Pick 10 to 20 testers (juniors, one or two faculty). Give them the web link and the Windows installer, plus a one-page "what to try" sheet.
- Task 10: Collect feedback weekly. Sort it: bug, confusing, missing tool, nice to have. Decide the fix list with Siam.

**Months 3 and 4 (Mar, Apr): improve and extend**
- Task 11: Fix and polish from feedback (clearer inputs, error messages, mobile layout).
- Task 12: Procurement tools: weighted-score sourcing, total cost of ownership, RFQ comparison, spend analysis, make-or-buy.
- Task 13: KPIs and planning tools: OTIF, inventory turns, cash-to-cash, break-even, basic S&OP and MRP.
- Task 14: Study mode: formula explained, worked example, practice question, answer with steps, optional Bangla labels.
- Task 15: Android build (Capacitor). Second test wave.

**Month 5 (May): organisation features**
- Task 16: Saved projects, folders, export and import, shareable reports (PDF or print).
- Task 17: Performance, accessibility, offline behaviour. Security review of anything that touches files.
- Task 18: Optional: a pilot with one real small business, only with clear consent and no sensitive data.

**Month 6 (Jun): finalise**
- Task 19: Final test round. Regression: every old calculation still gives the same result.
- Task 20: Decide free and premium limits from real usage numbers. Decide accounts, payments (bKash, SSLCommerz) and hosting only if tiers go ahead.
- Task 21: Public release notes, documentation, licence, and a portfolio write-up. Tell Siam honestly which parts were AI-built.

## 6. Antigravity working rules (put these in the repo rules file)
- Free-tier quota is limited and resets weekly. Keep each task small so one run does one job. Do not ask the agent to "build the whole app".
- Always work on a branch per task. Commit often. Never work on `main` directly.
- Every calculation lives in a pure function with tests. A task is not done until `npm test` passes.
- No secrets in the repo, ever. No real client or personal data in examples.
- The agent must show a short summary and the list of changed files after each run. Siam reviews the diff before committing.
- Do not add dependencies or frameworks unless the mastermind approved it.
- After a run, Siam returns here with the summary and test output. The mastermind reviews before the next step.

Quota note: Google's plans page groups the free plan with Google AI Plus, on a weekly quota, and developers report fast quota use and long waits after hitting the cap. Plan work in small steps and keep a fallback (for example, doing a task in this chat when the quota runs out).

## 7. Feedback and testing plan
- Every build has a version number shown in the app.
- Testers get a one-page sheet: 5 things to try, how to report a problem.
- Feedback form questions: which tool did you use, what were you trying to do, did it work, what was confusing, what is missing, would you use it again.
- Siam keeps one list of feedback and the mastermind helps rank it.
- Success signals for month 2: testers finish a task without help, results match what they calculate by hand, and they ask for more tools.

## 8. Risks
- Scope grows faster than time. Fix: finish each month's tasks before adding tools.
- Free-tier model limits slow the build. Fix: small tasks, tests as the safety net, mastermind reviews.
- Wrong numbers in a study tool do real harm to students. Fix: tests, hand-checked examples, and the working shown on screen.
- Time: job search and Master's application come first when dates collide. The plan can slip; the order of tasks should not.
- Licence: the two planners are MIT. Decide the new app's licence in Task 1, because a later paid tier needs a licence that allows it.

## 9. Open questions for Siam
1. App name. Until it is chosen the repos are `SCM-Toolkit-Planning` and `SCM-Toolkit`.
2. Licence for the new code repo (it is public during Phase 1; with no licence file it is all rights reserved).
3. Languages: English only, or English plus Bangla labels?
4. Exact start date, and weekly hours available.

## 10. First message to paste in the new chat
"Read `SCM-App-Handover.md` in this project. Search the previous chat in this project for the planner details when needed. You are the mastermind. Start with Task 1: ask me the open questions in section 9 one at a time, then give me the first step."
