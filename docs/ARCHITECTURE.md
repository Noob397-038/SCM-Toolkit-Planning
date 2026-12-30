# Architecture (approved 30 Dec 2026)

Web app, plain HTML, CSS and JavaScript modules. No framework, no build step in Phase 1. Served as static files.

## Layout of the code repo (target)
```
index.html                 launcher home page (a card per tool)
css/                       tokens.css (palette, fonts), base.css, components.css
js/core/
  tools.js                 registry: id, name, area, summary, status, path
  storage.js               the only module that saves/loads (local storage now), versioned JSON, export/import
  steps.js                 shared "show the working" panel
tools/<tool-id>/           one folder per tool: index.html, calc.js, tool.js, style.css
tests/                     one test file per tool (node --test)
assets/fonts/              self-hosted Anton, Cormorant Garamond, DM Sans
```

## Rules
- Each tool is its own folder and page. Tools do not import from each other; they use only `js/core` and `css`.
- Calculations are pure functions in `calc.js` and return `{ result, steps }`; each step has label, formula, values, value.
- All saving and loading goes through `storage.js`. No other module touches local storage.
- Shareable state in the URL hash, CSV export and print are kept from the planners.
- Installable-app support (manifest, service worker) and the Windows and Android wrappers come later (Tasks 7, 15, 17).
- Porting Inventory-Planner and Freight-Planner must keep their 36 tests passing and the results identical.

## Areas for the launcher
Inventory, Logistics, Procurement, Planning, KPIs, Study. Status tags: New, Beta, Stable.
