# Architecture, Configuration & Execution Mechanics

This reference documents every project-level configuration file, dependency, script, worker/parallelism rule, and execution command used in the framework.

---

## 1. `package.json` Specification

- **Module System**: `"type": "commonjs"` (note: Playwright config and specs can still use ES `import`/`export` syntax because Playwright transpiles test files, while Node utility scripts like `ExecutiveReport.js` use `require()`).
- **Dependencies (`devDependencies`)**:
  - `@playwright/test` — Test runner, browser automation, `APIRequestContext`, assertions, and HTML/JSON reporters.
  - `@faker-js/faker` — Runtime synthetic data generation (`Main_tests/Utils/testData.js`).
  - `@types/node` — Node.js TypeScript definitions for IDE IntelliSense.

### Standard NPM Scripts
| Script | Command | Purpose |
| :--- | :--- | :--- |
| `test` | `playwright test Main_tests/tests` | Run all UI specs |
| `test:api` | `playwright test Main_tests/api/Tests` | Run all API specs |
| `test:e2e:api` | `playwright test Main_tests/api/Tests/end2End.spec.js` | Run the serial CRUD API E2E lifecycle |
| `test:all` | `playwright test Main_tests` | Run both UI and API suites together |
| `test:headed` | `playwright test Main_tests/tests --headed` | Run UI specs with visible browser |
| `test:parallel` | `playwright test Main_tests/tests --workers=4` | Run UI specs with 4 parallel workers |

---

## 2. `playwright.config.js` Breakdown (Every Setting Explained)

All test discovery, parallelism, retries, reporting, diagnostics, and browser targets are driven by `playwright.config.js` via `defineConfig(...)`:

### Test Discovery
```js
testDir: './Main_tests',
testMatch: '**/*.spec.js',
```
- Placing `testDir` at `./Main_tests` with `**/*.spec.js` unifies both `Main_tests/tests/` (UI) and `Main_tests/api/Tests/` (API) under a single config without separate config files.

### Parallelism, Workers & CI Safety
```js
fullyParallel: true,
forbidOnly: !!process.env.CI,
retries: process.env.CI ? 2 : 0,
workers: process.env.CI ? 1 : undefined,
```
- **`fullyParallel: true`**: Individual `test()` blocks inside the same spec file run concurrently across available workers unless explicitly wrapped in `test.describe.serial(...)`.
- **`forbidOnly: !!process.env.CI`**: Fails the CI build immediately if a developer accidentally commits `test.only(...)`.
- **`retries`**: `0` locally (fast feedback while debugging) and `2` in CI (absorbs transient network/UI timing flakiness).
- **`workers`**: `undefined` locally (Playwright auto-scales to half of CPU cores, or overridden via `--workers=4`) and `1` in CI (stable deterministic execution on shared 2-vCPU CI runners, unless sharding is enabled).

### Reporters (Dual Output)
```js
reporter: [
  ['html', { outputFolder: 'playwright-report', open: 'on-failure' }],
  ['json', { outputFile: 'test-results/results.json' }],
],
```
- **HTML Reporter**: Outputs interactive report to `playwright-report/`; opens automatically locally on failure.
- **JSON Reporter**: Outputs machine-readable execution JSON to `test-results/results.json`, which `ExecutiveReport.js` consumes.

### Shared Runtime & Diagnostics (`use`)
```js
use: {
  baseURL: process.env.BASE_URL || 'https://<your-app-domain>',
  trace: 'retain-on-failure',
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
},
```
- **`baseURL`**: Enables relative URLs in UI tests (`await page.goto('/')`, `await page.goto('/login')`) and relative endpoints in API clients (`'/api/productsList'`).
- **`trace: 'retain-on-failure'`**: Records full DOM snapshots, console logs, and network waterfall, keeping `trace.zip` only when a test fails.
- **`screenshot: 'only-on-failure'`**: Captures failure-point PNG without bloating passing runs.
- **`video: 'retain-on-failure'`**: Records WebM video and deletes it automatically on pass, keeping it only on failure.

### Browser Projects (`projects`)
```js
projects: [
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'] },
  },
],
```
- Defaults to `Desktop Chrome` (`chromium`). Additional browsers (`firefox`, `webkit`, mobile viewports) can be uncommented when cross-browser testing is required.

---

## 3. Execution Modes Inside Test Files

### A. Parallel Describe Block
Used when multiple independent UI E2E flows exist in one spec file:
```js
test.describe('Regression flow checkout', () => {
  test.describe.configure({ mode: 'parallel' });
  // Independent tests that each generate their own dynamic user via Faker
});
```

### B. Serial Describe Block (Dependent State / CRUD Chain)
Used when steps share mutable state created in `beforeAll` or previous steps (e.g., `Signup -> Login -> Update -> Delete`):
```js
test.describe.serial('User life cycle - End to End Regression flow', { tag: '@regressionE2EApi' }, () => {
  let entity;

  test.beforeAll(() => {
    entity = generateUser();
  });

  test('step 1: create', async ({ ... }) => { ... });
  test('step 2: verify', async ({ ... }) => { ... });
  test('step 3: update', async ({ ... }) => { ... });
  test('step 4: delete', async ({ ... }) => { ... });
});
```
- If any step fails in `test.describe.serial`, subsequent steps in that block are skipped automatically.

### C. Per-Test Timeout Override
Long multi-page E2E UI flows explicitly extend timeout inside the test:
```js
test.setTimeout(60_000);
```

### D. Tagging & Selective Execution (`--grep`)
Tags are attached via Playwright's native options object on `test()` or `test.describe()`:
```js
test('login and logout', { tag: '@login' }, async ({ page, loginPage }) => { ... });
test.describe.serial('E2E API Flow', { tag: '@regressionE2EApi' }, () => { ... });
```
Run subsets cleanly via CLI:
```bash
npx playwright test --grep "@regression"
npx playwright test --grep "@regressionE2EApi"
npx playwright test --grep "@login"
```

---

## 4. `.gitignore` Requirements

Always exclude generated outputs and dependencies from version control:
```gitignore
node_modules/
/test-results/
/playwright-report/
/blob-report/
/playwright/.cache/
/playwright/.auth/
```
