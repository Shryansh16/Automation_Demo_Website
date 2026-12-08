# Executive Reporting & CI/CD Pipeline Architecture

This reference documents how raw Playwright execution output is converted into a stakeholder HTML dashboard (`ExecutiveReport.js`) and automated via GitHub Actions (`.github/workflows/playwright.yml`).

---

## 1. Custom Executive Report Generator (`ExecutiveReport.js`)

`ExecutiveReport.js` is a zero-dependency Node.js script (uses only `fs` and `path`) that converts `test-results/results.json` into a standalone, responsive `Executive_Report.html`. A clean, target-agnostic copy is bundled at [../resources/ExecutiveReport.js](../resources/ExecutiveReport.js) (configurable via `REPORT_PROJECT_NAME` and `REPORT_SUITE_NAME` env vars).

### Data Pipeline
1. **Input Guard**: Checks `path.resolve('test-results/results.json')`. Exits with code `1` and a helpful command hint if missing.
2. **Recursive Suite Traversal (`processSuite`)**:
   - Walks `data.suites` recursively, building breadcrumb suite titles (`parentTitle › suite.title`).
   - Iterates `suite.specs` -> `spec.tests`.
   - Reads `results[results.length - 1]` so retried tests reflect their **final** attempt outcome, duration, error message, and attachments.
   - Normalizes Playwright JSON statuses:
     - `'expected'` -> `'passed'`
     - `'unexpected'` -> `'failed'`
     - `'skipped'` -> `'skipped'`
3. **KPI Aggregation**:
   - Computes `totalTests`, `passedTests`, `failedTests`, `skippedTests`, `passPercentage` (1 decimal place), and `totalDuration` formatted as `Xh Ym Zs`.
   - Sets overall status badge: `PASSED`, `FAILED` (if `failedTests > 0`), or `PASSED WITH SKIPPED TESTS`.
4. **Attachment & Diagnostic Linking**:
   - Converts each attachment's absolute path into a relative forward-slash path (`path.relative(...).replace(/\\/g, '/')`) so links work cleanly in `Executive_Report.html`.
   - Labels attachments automatically by `name` / `contentType`:
     - `image/png` or `screenshot` -> `Screenshot`
     - `video/webm` or `video` -> `Video`
     - `trace` -> `Trace`
5. **Security & Output**:
   - Escapes all dynamic strings (`title`, `suite`, `error`, `executionDate`) with `escapeHtml()` before rendering.
   - Wraps stack traces in collapsible `<details><summary>View Error</summary><pre>...</pre></details>`.
   - Writes `Executive_Report.html` and logs summary metrics to stdout.

### Execution Command
```bash
npx playwright test && node ExecutiveReport.js
```
*(In CI, run `node ExecutiveReport.js` with `if: always()` so the executive report is generated even when tests fail.)*

---

## 2. CI/CD Pipeline Architecture (`.github/workflows/playwright.yml`)

### Baseline CI Flow
1. Trigger on `push` and `pull_request` to `main` / `master` (plus optional `schedule` cron for nightly regression and `workflow_dispatch` for manual tag runs).
2. Checkout code (`actions/checkout@v4`).
3. Setup Node.js LTS (`actions/setup-node@v4` with `cache: 'npm'`).
4. Install exact dependencies (`npm ci`).
5. Install Playwright browsers + OS deps (`npx playwright install --with-deps chromium` or `--with-deps`).
6. Run tests (`npx playwright test`) with secrets injected via `env:`.
7. Generate Executive Report (`if: always()`, `run: node ExecutiveReport.js`).
8. Upload diagnostic artifacts (`if: ${{ !cancelled() }}`):
   - `playwright-report/`
   - `test-results/` (failure traces, videos, screenshots)
   - `Executive_Report.html`

### Optional GitHub Pages Deployment (CD)
To publish `Executive_Report.html` and `playwright-report/` to a live URL:
1. Grant job permissions: `pages: write`, `id-token: write`.
2. Copy `Executive_Report.html` -> `_site/index.html` and `playwright-report/` -> `_site/playwright-report/`.
3. Run `actions/upload-pages-artifact@v3` (`path: _site`) and `actions/deploy-pages@v4`.
