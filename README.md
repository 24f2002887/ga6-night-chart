# GA6 Night Chart — unattended watcher

Polls the GA6 "The chart without a CSV" question (`q-night-chart-server`) **every
30 seconds** from GitHub Actions, so it runs even when the laptop is off.

When a chart window opens it:

1. opens `/questionData` in headless Chromium (Playwright),
2. dumps chart-library data, SVG/DOM nodes, hover tooltips and JSON responses,
3. extracts the exact revenue per date code (Gemini vision as a last-resort fallback),
4. writes `report.json` (+ `extract.txt`), commits and pushes,
5. submits the commit permalink to the GA6 grader.

## Live dashboard + log

**https://24f2002887.github.io/ga6-night-chart/**
(alias: `https://24f2002887.github.io/ga6-night-chart/`, which redirects here)
