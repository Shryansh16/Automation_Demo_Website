# Starter Templates (Target-Agnostic)

Copy and adapt these templates when bootstrapping a new project in the same architecture. Replace `<placeholders>` with target application details.

---

## 1. `package.json`

```json
{
  "name": "playwright-hybrid-framework",
  "version": "1.0.0",
  "description": "Hybrid UI & API Playwright Automation Framework",
  "type": "commonjs",
  "scripts": {
    "test": "playwright test Main_tests/tests",
    "test:api": "playwright test Main_tests/api/Tests",
    "test:e2e:api": "playwright test Main_tests/api/Tests/end2End.spec.js",
    "test:all": "playwright test Main_tests",
    "test:headed": "playwright test Main_tests/tests --headed",
    "test:parallel": "playwright test Main_tests/tests --workers=4",
    "report:exec": "node ExecutiveReport.js"
  },
  "devDependencies": {
    "@faker-js/faker": "^10.6.0",
    "@playwright/test": "^1.63.0",
    "@types/node": "^26.6.2"
  }
}
```

---

## 2. `playwright.config.js`

```js
// @ts-check
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './Main_tests',
  testMatch: '**/*.spec.js',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['html', { outputFolder: 'playwright-report', open: 'on-failure' }],
    ['json', { outputFile: 'test-results/results.json' }],
  ],
  use: {
    baseURL: process.env.BASE_URL || 'https://<your-base-url>',
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
});
```

---

## 3. `Main_tests/Utils/testData.js`

```js
import { faker } from '@faker-js/faker';

export function generateUser() {
  const firstName = faker.person.firstName();
  const lastName = faker.person.lastName();
  const email = faker.internet.email({ firstName, lastName });

  return {
    firstName,
    lastName,
    fullName: `${firstName} ${lastName}`,
    email,
    password: `test.${firstName.toLowerCase()}.${lastName.toLowerCase()}.${faker.string.alpha(6)}@123`,
    company: faker.company.name(),
    address1: faker.location.streetAddress(),
    address2: faker.location.secondaryAddress(),
    zipcode: faker.location.zipCode('#####'),
    mobile_number: faker.string.numeric(10),
    month: faker.date.month(),
    day: faker.number.int({ min: 1, max: 28 }).toString(),
    year: faker.number.int({ min: 1970, max: 2000 }).toString(),
  };
}
```

---

## 4. `Main_tests/Utils/fixtures.js`

```js
import { test as baseTest, expect } from '@playwright/test';
import { LoginPage } from '../pages/login_Page';
import { UserApi } from '../api/Pages/userApi';

export const test = baseTest.extend({
  loginPage: async ({ page }, use) => {
    const login = new LoginPage(page);
    await use(login);
  },

  userApi: async ({ request }, use) => {
    const api = new UserApi(request);
    await use(api);
  },
});

export { expect };
```

---

## 5. UI Page Object + Spec (`Main_tests/pages/login_Page.js` & `Main_tests/tests/login.spec.js`)

```js
// Main_tests/pages/login_Page.js
import { expect } from '@playwright/test';

export class LoginPage {
  constructor(page) {
    this.page = page;
    this.emailInput = page.locator('[data-qa="login-email"]');
    this.passwordInput = page.locator('[data-qa="login-password"]');
    this.loginButton = page.getByRole('button', { name: 'Login', exact: true });
    this.logoutLink = page.locator('a[href="/logout"]');
  }

  async login(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }

  async logout() {
    await this.logoutLink.click();
  }
}
```

```js
// Main_tests/tests/login.spec.js
import { test, expect } from '../Utils/fixtures';

test('valid login and logout', { tag: '@login' }, async ({ page, loginPage }) => {
  await page.goto('/login');
  await loginPage.login(process.env.TEST_EMAIL, process.env.TEST_PASSWORD);
  await expect(loginPage.logoutLink).toBeVisible();
  await loginPage.logout();
});
```

---

## 6. API Service Object + Serial E2E Spec

```js
// Main_tests/api/Pages/userApi.js
export class UserApi {
  constructor(request) {
    this.request = request;
    this.createEndpoint = '/api/createAccount';
    this.updateEndpoint = '/api/updateAccount';
    this.deleteEndpoint = '/api/deleteAccount';
  }

  async createUser(user) {
    return await this.request.post(this.createEndpoint, { form: user });
  }

  async updateUser(user) {
    return await this.request.put(this.updateEndpoint, { form: user });
  }

  async deleteUser({ email, password }) {
    return await this.request.delete(this.deleteEndpoint, { form: { email, password } });
  }
}
```

```js
// Main_tests/api/Tests/end2End.spec.js
import { test, expect } from '../../Utils/fixtures';
import { generateUser } from '../../Utils/testData';

test.describe.serial('User lifecycle E2E flow', { tag: '@regressionE2EApi' }, () => {
  let user;

  test.beforeAll(() => {
    user = generateUser();
  });

  test('create user', async ({ userApi }) => {
    const response = await userApi.createUser(user);
    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body.responseCode).toBe(201);
  });

  test('update user', async ({ userApi }) => {
    user = { ...generateUser(), email: user.email, password: user.password };
    const response = await userApi.updateUser(user);
    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body.responseCode).toBe(200);
  });

  test('delete user', async ({ userApi }) => {
    const response = await userApi.deleteUser({ email: user.email, password: user.password });
    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body.responseCode).toBe(200);
  });
});
```

---

## 7. `.github/workflows/playwright.yml`

```yaml
name: Playwright Tests
on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm
      - name: Install dependencies
        run: npm ci
      - name: Install Playwright Browsers
        run: npx playwright install --with-deps chromium
      - name: Run Playwright tests
        run: npx playwright test
        env:
          BASE_URL: ${{ vars.BASE_URL }}
      - name: Generate Executive Report
        if: always()
        run: node ExecutiveReport.js
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: test-reports
          path: |
            playwright-report/
            Executive_Report.html
          retention-days: 30
```
