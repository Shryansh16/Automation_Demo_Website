---
name: playwright-hybrid-framework
description: >-
  Architectural blueprint, coding conventions, configuration, fixture injection,
  test data generation, execution strategy, and custom executive reporting guide
  for a hybrid Playwright UI and REST API test automation framework (JavaScript
  CommonJS, POM + Service Object Model). Use when scaffolding a new Playwright
  project or writing new UI pages, API clients, fixtures, tests, reports, or
  CI/CD pipelines in this exact style.
---

# Playwright Hybrid UI & API Framework Blueprint

Use this skill whenever an AI agent needs to scaffold a new test automation project or add tests, page objects, API clients, fixtures, reports, or CI workflows following this framework's exact architecture and coding conventions.

> **Target-Agnostic Rule**: Never hardcode a specific project's URLs, credentials, or domain copy from examples. Always inject the application base URL via `playwright.config.js` (`use.baseURL`) and load environment-specific secrets via `process.env`.

---

## Core Architectural Principles

1. **Hybrid UI + API Under One Roof**: Browser UI tests (`Main_tests/tests/`) and REST API tests (`Main_tests/api/Tests/`) share one `playwright.config.js`, one custom fixture registry (`Main_tests/Utils/fixtures.js`), and one dynamic data layer (`Main_tests/Utils/testData.js`).
2. **Page Object Model (POM) for UI (`Main_tests/pages/`)**: Every page/feature is a class receiving `page` in `constructor(page)`. All locators are defined on `this.*` inside the constructor; business flows and assertions live in `async` methods.
3. **Service Object Model for API (`Main_tests/api/Pages/`)**: Every API resource is a class receiving `request` (`APIRequestContext`) in `constructor(request)` with `this.endpoint = '/api/<resource>'`. Methods wrap HTTP calls and return the raw Playwright `APIResponse`.
4. **Zero Manual Class Instantiation in Specs**: Every UI Page Object and API Service Object is registered in `Main_tests/Utils/fixtures.js` via `baseTest.extend({...})`. Specs import `{ test, expect }` from `Utils/fixtures` and destructure only the fixtures they need.
5. **Dynamic, Collision-Free Test Data (`@faker-js/faker`)**: User/entity payloads are generated dynamically per test via factory functions in `Main_tests/Utils/testData.js`. Specs override individual properties via object spread (`{ ...generateUser(), email: ... }`) for negative or update scenarios.
6. **Parallel by Default, Serial Only for Dependent Lifecycles**: Global `fullyParallel: true` with CI guardrails (`forbidOnly`, `retries: 2`, `workers: 1` when `process.env.CI` is truthy). Dependent multi-step CRUD flows use `test.describe.serial(...)`.
7. **Built-In Diagnostics + Executive HTML Dashboard**: Playwright generates HTML + JSON (`test-results/results.json`) reports plus `retain-on-failure` traces/videos and `only-on-failure` screenshots. `ExecutiveReport.js` transforms `test-results/results.json` into a standalone stakeholder dashboard (`Executive_Report.html`).

---

## Directory Structure Blueprint

```text
<Project_Root>/
├── .github/
│   └── workflows/
│       └── playwright.yml            # CI pipeline (install, browsers, run, upload report)
├── Main_tests/
│   ├── api/
│   │   ├── Pages/                    # API Service Objects (*Api.js / *API.js)
│   │   └── Tests/                    # API Specs (*.spec.js)
│   ├── data/                         # Static test assets (upload files, Download/ folder)
│   │   └── Download/                 # Runtime downloaded artifacts (e.g. invoices)
│   ├── pages/                        # UI Page Objects (*_Page.js / *page.js)
│   ├── tests/                        # UI Specs (*.spec.js)
│   └── Utils/
│       ├── fixtures.js               # Centralized test.extend() dependency injection
│       └── testData.js               # @faker-js/faker data factories
├── ExecutiveReport.js                # Node.js JSON -> Executive_Report.html generator
├── playwright.config.js              # Global Playwright test, browser & reporter config
├── package.json                      # CommonJS config, scripts, devDependencies
└── .gitignore                        # Ignore node_modules/, test-results/, playwright-report/
```

---

## Agent Workflow: How to Build or Extend in This Framework

Follow these exact steps depending on the task:

### A. Scaffolding a New Project From Scratch
1. Read [Architecture, Config & Execution](./references/architecture-and-config.md) for `package.json`, `playwright.config.js`, workers, retries, tags, and npm scripts.
2. Copy and adapt starter files from [Starter Templates](./examples/templates.md).
3. Set up `ExecutiveReport.js` and `.github/workflows/playwright.yml` using [Reporting & CI/CD](./references/reporting-and-ci.md).

### B. Adding a New UI Feature / Test
1. **Page Object**: Create `Main_tests/pages/<feature>_Page.js` following the UI POM rules in [Coding Patterns](./references/coding-patterns.md).
2. **Register Fixture**: Import the new class in `Main_tests/Utils/fixtures.js` and register `<feature>Page: async ({ page }, use) => { ... }`.
3. **Write Spec**: Create `Main_tests/tests/<feature>.spec.js`, importing `{ test, expect }` from `../Utils/fixtures`. Navigate with relative paths (`await page.goto('/')` or `'/login'`) so `baseURL` controls the environment.
4. **Verify**: Run `npx playwright test Main_tests/tests/<feature>.spec.js --list` to confirm discovery, then execute the spec.

### C. Adding a New API Endpoint / Test
1. **Service Object**: Create `Main_tests/api/Pages/<resource>Api.js` following the API Service rules in [Coding Patterns](./references/coding-patterns.md).
2. **Register Fixture**: Import in `Main_tests/Utils/fixtures.js` and register `<resource>Api: async ({ request }, use) => { ... }`.
3. **Write Spec**: Create `Main_tests/api/Tests/<resource>.spec.js`, importing `{ test, expect }` from `../../Utils/fixtures`. Validate HTTP status, JSON payload status/messages, schema properties (`expect.objectContaining`), and negative/unsupported HTTP method cases.
4. **Verify**: Run `npx playwright test Main_tests/api/Tests/<resource>.spec.js`.

### D. Running Tests & Generating Reports
1. Execute tests via npm scripts (`npm test`, `npm run test:api`, `npm run test:all`, `npm run test:parallel`, or tag filtering with `--grep "@tag"`).
2. Generate the executive dashboard: `node ExecutiveReport.js`.
3. Inspect standard report: `npx playwright show-report`.

---

## Reference Index (Load On Demand)

- [Architecture, Config & Execution](./references/architecture-and-config.md) — `package.json`, `playwright.config.js`, workers, parallel/serial modes, tags, CLI commands.
- [Coding Patterns & Conventions](./references/coding-patterns.md) — Exact POM, API Service, `fixtures.js`, `testData.js`, locator, assertion, upload/download, and E2E chaining patterns.
- [Reporting & CI/CD](./references/reporting-and-ci.md) — `ExecutiveReport.js` JSON parsing spec, attachment linking, and GitHub Actions workflow.
- [Starter Templates](./examples/templates.md) — Clean, URL-agnostic boilerplate files ready to copy into any new repository.
- [ExecutiveReport.js Template](./resources/ExecutiveReport.js) — Zero-dependency Node.js report generator script ready to copy to the new project root.
