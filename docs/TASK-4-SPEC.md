# Task 4 spec: port the two planners into the shell

Goal: port Inventory-Planner and Freight-Planner into the SCM-Toolkit shell with IDENTICAL calculation results, then add a "Show the working" panel to each. Port first, then extend.

Work in the code repo `SCM-Toolkit`, on `main` (see docs/START-HERE.md step 0). `reference/inventory-planner` and `reference/freight-planner` hold copies of the two finished tools (own code). Never edit `reference/`. Read first: `js/core/tools.js`, `js/core/steps.js`, `tools/eoq/index.html`, `tools/eoq/tool.js`, `tools/eoq/style.css`, `css/tokens.css`, `css/components.css`, `tests/tools.test.js`, `tests/launcher.test.js`, and both reference tools completely.

Rules for the run: after each subtask run `npm test`; commit only when it passes, with a short message that says what and why. Never weaken, delete or edit the assertions of a test to make it pass. No new dependencies, framework, build step or network calls. No long dash characters. Only `js/core/storage.js` may touch localStorage.

## F0. Baseline
`git pull`. Run `npm test` (note the count, expected 55). Run `node --test reference/inventory-planner/tests/*.test.js` and the same for freight-planner (expected 18 and 18).

## F1. Inventory Planner calculations
- `tools/inventory-planner/calc.js` and `charts.js`: exact copies of `reference/inventory-planner/js/calc.js` and `charts.js`; verify with `cmp`.
- `tests/inventory-planner.test.js`: copy of the reference `tests/calc.test.js` with ONLY the import path changed (`../tools/inventory-planner/calc.js`); verify with `diff`. All 18 pass.

## F2. Freight Planner calculations
Same way: `tools/freight-planner/calc.js` (byte-identical), `tests/freight-planner.test.js` (only the import path changes). All 18 pass.

## F3. Identity test (temporary)
`tests/port-identity.test.js`, with a comment at the top saying it is deleted together with `reference/`. Import every export from the reference calc and the ported calc and assert deep equality (JSON round trip) over a wide input set:
- Inventory: at least 8 item inputs (holding modes, service levels 50 to 99.9, lead time with and without variability, with and without currentQty, small and large demand); several price-break tier sets; several `parseItems` texts including bad lines; `abcAnalysis` with different cut-offs.
- Freight: at least 8 line sets and rate sets (several lines, heavy cargo, light bulky cargo, oversize cartons, invalid lines, with and without shipment value) through `validate`, `oversize`, `totals`, `airQuote`, `lclQuote`, `fclSingle`, `fclMix`, `co2`, `transitFinance`, `compare`; plus deep equality of `CONTAINERS`, `DEFAULT_RATES`, `INCOTERMS`, `INCOTERM_LEGS`.

## F4. Inventory Planner page
- `tools/inventory-planner/index.html` based on the reference page, using the shell: link `../../css/tokens.css`, `base.css`, `components.css`, then the tool's own `style.css` last. Add an "All tools" link to `../../index.html` and the footer "Designed by Siam, built with AI assistance. Examples use sample data." Keep every control, id and section of the original. Remove the `@font-face` lines and the font preload (fonts come from the shared tokens). Keep the inline favicon.
- `tools/inventory-planner/style.css`: the original stylesheet without `@font-face`. If shared css changes how the page looks compared with the reference, fix it inside the tool's own stylesheet (scope with a body class such as `tool-inventory-planner`); do not edit the shared css files.
- `tools/inventory-planner/tool.js`: copy of the reference `app.js` with only import paths changed. Keep their rendering code (innerHTML with the `esc` helper) and their own CSV and URL hash code exactly as is. Hardening is a later task.

## F5. Freight Planner page
Same way: `tools/freight-planner/index.html`, `style.css`, `tool.js`.

## F6. Registry
In `js/core/tools.js` set `inventory-planner` and `freight-planner` to `available: true`, status `"Beta"`. Update `tests/tools.test.js` and `tests/launcher.test.js` only where an assertion must change (list each in the summary); add tests that both are available and linkable.

## F7. Show the working (new files, calc.js untouched)
- `tools/inventory-planner/steps.js`: `buildInventorySteps(inputs, plan)` returns steps in the shape `js/core/steps.js` expects, for: holding cost per unit (if derived), EOQ, orders per year, safety stock, reorder point, yearly ordering cost, yearly holding cost, total. Every number comes from the `planItem` result; compute nothing differently. `tests/inventory-steps.test.js`: for the default example (annualDemand 12000, orderCost 60, unitCost 25, holdingRate 20, leadTimeDays 14, demandStdDaily 6, serviceLevel 95, workingDays 365) each step value equals the matching `planItem` field, `validateSteps` returns no problems, plus at least 2 other input sets.
- `tools/freight-planner/steps.js`: `buildFreightSteps(lines, rates, value)` for totals (cartons, CBM, kg), air chargeable weight and air cost, LCL cost, cheapest FCL mix cost, and cost of money in transit when a value is given. Numbers come from the calc functions. `tests/freight-steps.test.js` checks each step value against the calc output for the default line and at least 2 other line sets.
- Show a "Show the working" panel in each tool page with `renderSteps`, under the main answer, updated whenever results update. The only change allowed in `tool.js` beyond import paths is the few lines that call it.

## F8. Browser check
Serve the folder with a one-off static server. Compare `reference/<tool>/index.html` and `tools/<tool>/index.html` at 1280px and 360px wide: same numbers, same layout.
- Inventory default: EOQ 537, reorder point 497, safety stock 37, yearly cost 302,868, price-break saving 18,195.
- Freight default: cheapest FCL mix 1 x 40 ft + 1 x 20 ft at 4,100.
Also: launcher shows both as links with Beta badges; the back link works; fonts load with no 404; no console errors; no external requests; the working panel opens and matches the page; changing an input updates results and working; the URL hash share link restores inputs after reload; the ABC tab works with a sample list. Say plainly what could not be checked (downloads, print preview, clipboard).

## F9. Finish
`npm test`; `git status`; `git log --oneline -15`; no long dashes; no localStorage outside `js/core/storage.js`; `cmp` again on both calc.js and charts.js. Push `main`. Summary: what changed per commit, files, test counts before and after, changed assertions and why, browser checks done and not done, uncertainties. Update `docs/TASKS.md` and `docs/DECISIONS.md` in this repo.

After Task 4 is reviewed by Siam: delete `reference/` and `tests/port-identity.test.js` in one commit.
