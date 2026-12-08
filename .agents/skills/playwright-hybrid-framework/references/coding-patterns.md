# Coding Patterns & Conventions

Follow these exact implementation patterns when creating or updating files in any project built on this architecture.

---

## 1. Custom Playwright Fixtures (`Main_tests/Utils/fixtures.js`)

All UI Page Objects and API Service Clients are instantiated **only** inside `Utils/fixtures.js` using `baseTest.extend({...})`, and `{ test, expect }` are re-exported from it.

### Rules
- UI fixtures receive `{ page }` and instantiate `new PageClass(page)`.
- API fixtures receive `{ request }` (`APIRequestContext`) and instantiate `new ApiServiceClass(request)`.
- Every test spec imports `{ test, expect }` from `../Utils/fixtures` (UI) or `../../Utils/fixtures` (API) — never directly from `@playwright/test`.

```js
import { test as baseTest, expect } from '@playwright/test';
import { LoginPage } from '../pages/login_Page';
import { ProductsAPI } from '../api/Pages/ProductsApi';

export const test = baseTest.extend({
  // UI Page Fixtures
  loginPage: async ({ page }, use) => {
    const login = new LoginPage(page);
    await use(login);
  },

  // API Service Fixtures
  ProductApi: async ({ request }, use) => {
    const productApiInstance = new ProductsAPI(request);
    await use(productApiInstance);
  },
});

export { expect };
```

---

## 2. Dynamic Test Data Factory (`Main_tests/Utils/testData.js`)

Use `@faker-js/faker` to generate isolated, collision-free data at runtime so parallel workers never collide on duplicate emails or names.

### Rules
- Export pure factory functions (e.g., `generateUser()`).
- Derive predictable, rule-compliant passwords or identifiers from generated fields so validation requirements (length, special chars, digits) always pass.
- Return a flat, ready-to-use object containing both UI-friendly (`fullName`, `firstName`, `lastName`) and API-friendly (`day`, `month`, `year`, `mobile_number`) fields.
- In specs, override properties via object spread when testing updates or negative cases:
  ```js
  const updatedUser = { ...generateUser(), email: existingUser.email, password: existingUser.password };
  const invalidUser = { ...generateUser(), email: 'invalid-email' };
  ```

---

## 3. UI Page Object Model (`Main_tests/pages/*_Page.js`)

### Rules
1. **Constructor**: Store `this.page = page` and define **all locators** as `this.<elementName>` properties in the constructor.
2. **Locator Priority**:
   - Prefer `data-qa` / `data-testid` attributes: `page.locator('[data-qa="login-email"]')`
   - Semantic roles: `page.getByRole('button', { name: 'Login', exact: true })`
   - IDs & semantic CSS: `page.locator('#quantity')`, `page.locator('a[href="/logout"]')`
   - Filtered collections: `this.productList.filter({ hasText: 'Product Name' })`
3. **Encapsulated Flows + Assertions**: Group cohesive user actions into semantic `async` methods (e.g., `login(email, password)`, `fillAddress(...)`, `verifySuccessMessage()`), keeping assertions (`expect(this.locator)...`) inside verification methods or directly alongside the flow where appropriate.
4. **Special Browser Interactions**:
   - **Native Alert / Confirm Dialogs**: Register `this.page.once('dialog', (dialog) => dialog.accept())` *immediately before* clicking the trigger button.
   - **File Uploads**: `await this.uploadInput.setInputFiles('Main_tests/data/sample.pdf')`.
   - **File Downloads**: Capture `waitForEvent('download')` before clicking download, then await and save into `Main_tests/data/Download/`:
     ```js
     const path = require('path');
     const downloadPromise = this.page.waitForEvent('download');
     await this.downloadButton.click();
     const download = await downloadPromise;
     const filePath = path.join(process.cwd(), 'Main_tests', 'data', 'Download', download.suggestedFilename());
     await download.saveAs(filePath);
     ```
   - **Scroll Before Input**: Use `await this.input.scrollIntoViewIfNeeded()` for footer/below-the-fold elements.
5. **URL Assertions**: When checking `toHaveURL`, prefer relative or config-aligned patterns rather than hardcoding a single environment domain when portability across staging/prod is needed.

---

## 4. API Service Object Model (`Main_tests/api/Pages/*Api.js`)

### Rules
1. **Constructor**: Store `this.request = request` and `this.endpoint = '/api/<resource>'`.
2. **Thin Transport Methods**: Each method performs one HTTP call (`get`, `post`, `put`, `delete`) and returns the raw `APIResponse` so the test spec retains full control over status, header, and body assertions.
3. **Payload Format**: Pass form-encoded bodies with `{ form: { ... } }` (or `{ data: { ... } }` for JSON APIs) consistently per endpoint contract.

```js
export class ResourceApi {
  constructor(request) {
    this.request = request;
    this.endpoint = '/api/resource';
  }

  async getAll() {
    return await this.request.get(this.endpoint);
  }

  async create(payload) {
    return await this.request.post(this.endpoint, {
      form: {
        name: payload.fullName,
        email: payload.email,
      },
    });
  }
}
```

---

## 5. Test Specification Conventions

### UI Spec Pattern (`Main_tests/tests/*.spec.js`)
- Navigate using relative paths (`await page.goto('/')`, `await page.goto('/login')`) relying on `baseURL` in `playwright.config.js`.
- Destructure `page` and only the needed Page Object fixtures: `async ({ page, loginPage }) => { ... }`.
- Clean up dynamically created UI accounts at the end of registration/checkout tests (e.g., `await signupPage.deleteAccount()`) so test environments stay clean.

### API Spec Pattern (`Main_tests/api/Tests/*.spec.js`)
Every API endpoint should have both **positive** and **negative** coverage:
1. **HTTP Status Assertion**: `expect(response.status()).toBe(200)` (or expected HTTP code).
2. **Response Body Parsing**: `const body = await response.json()` (or `JSON.parse(await response.text())` if the server returns `text/html` JSON).
3. **Contract / Schema Assertions**:
   - Check array non-null/defined/non-empty (`expect(Array.isArray(body.items)).toBe(true)`).
   - Check required keys and runtime types using `expect.objectContaining`:
     ```js
     expect(sampleItem).toEqual(
       expect.objectContaining({
         id: expect.any(Number),
         name: expect.any(String),
         price: expect.any(String),
       })
     );
     ```
4. **Negative & Method Validation**:
   - Missing required params -> validate `400` response code + error message.
   - Non-existent resource / wrong credentials -> validate `404` or empty array `[]`.
   - Unsupported HTTP method (e.g., `POST` on a `GET`-only endpoint, `DELETE` on a `POST` endpoint) -> validate `405 Method Not Allowed`.
5. **Self-Cleaning CRUD Tests**: When a test creates a record (`POST`), also test/clean it up (`DELETE`) or verify it in a `test.describe.serial` E2E lifecycle (`Create -> Read/Login -> Update -> Delete`).
