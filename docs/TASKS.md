# Task board

Status key: [ ] to do, [~] in progress, [x] done. One subtask at a time. Finish a task before starting the next. Subtasks are added when a month starts.

Last updated: 30 Dec 2026 (repos prepared, no build task started)

## Month 1 (Jan 2027): foundation and own testing
- [x] Task 1: Decide architecture. Web app (installable), launcher home page, plain JavaScript modules, tool registry, storage module. Confirm app name, licence.
  - [x] 1.1 App name, licence, language, hours decided (see DECISIONS.md).
  - [x] 1.2 Architecture approved by Siam on 30 Dec 2026 (see docs/ARCHITECTURE.md).
- [~] Task 2: Set up the Antigravity workspace: code repo, rules file, test command, folder layout, branches (`main`, `dev`, `fix/...`).
  - [x] 2.1 Code repo SCM-Toolkit prepared on 30 Dec 2026: README, `AGENTS.md` rules file, `.gitignore`, placeholder page, branches `main` and `dev`.
  - [x] 2.2 Siam protected `main` and set Pages to deploy from `dev` (30 Dec 2026). Preview works at https://noob397-038.github.io/SCM-Toolkit/
  - [x] 2.3 Antigravity opened on `F:\SCM Toolkit`, branch `dev`. Read-only check passed on 30 Dec 2026 (Gemini Hydrogen Medium, Fast mode, Request Review): it listed the 5 files and all 15 rules of `AGENTS.md`.
  - [ ] 2.4 Folder layout and test command (after Task 1 settles the architecture).
- [ ] Task 3: App shell: launcher home page with a card per tool, design system from the planners, tool registry, single storage module.
- [ ] Task 4: Port Inventory-Planner and Freight-Planner into the shell with identical results (their 36 tests still pass).
- [ ] Task 5: Shared "show the working" panel (formula, inputs, steps, answer). Start with EOQ.
- [ ] Task 6: Add 2 or 3 new tools: demand forecasting, landed cost, supplier scorecard.
- [ ] Task 7: First Windows build. Siam tests it for 2 weeks and keeps a bug list.

## Month 2 (Feb): first real users
- [ ] Task 8: Version number and in-app feedback link.
- [ ] Task 9: Pick 10 to 20 testers, send the web link and installer, plus a one-page "what to try" sheet.
- [ ] Task 10: Collect and rank feedback weekly, agree the fix list.

## Months 3 and 4 (Mar, Apr): improve and extend
- [ ] Task 11: Fix and polish from feedback.
- [ ] Task 12: Procurement tools: weighted-score sourcing, total cost of ownership, RFQ comparison, spend analysis, make-or-buy.
- [ ] Task 13: KPIs and planning tools: OTIF, inventory turns, cash-to-cash, break-even, basic S&OP and MRP.
- [ ] Task 14: Study mode: formula explained, worked example, practice question, answer with steps.
- [ ] Task 15: Android build. Second test wave.

## Month 5 (May): organisation features
- [ ] Task 16: Saved projects, folders, export and import, shareable reports.
- [ ] Task 17: Performance, accessibility, offline behaviour, security review.
- [ ] Task 18: Optional pilot with one small business (consent, no sensitive data).

## Month 6 (Jun): finalise
- [ ] Task 19: Final test round and regression check.
- [ ] Task 20: Decide free and premium limits from real usage numbers.
- [ ] Task 21: Release notes, documentation, licence, portfolio write-up.
