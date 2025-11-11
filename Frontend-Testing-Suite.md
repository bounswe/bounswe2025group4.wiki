# Frontend Testing Suite

This document describes the testing architecture, tools, and setup instructions for the frontend of the Ethical Job Board &amp; Resume Mentorship platform. It explains how to run and extend unit, integration, and end-to-end (E2E) tests.

---

## Overview

The frontend testing suite ensures robustness, maintainability, and compliance with the Non-Functional Requirements (NFRs) defined in the Requirements Document.

| Test Level | Tool | Purpose | NFR Alignment |
|-------------|------|----------|----------------|
| Unit Tests | Vitest + React Testing Library | Validate individual components and pages | Maintainability, Robustness |
| Integration Tests | M2W | Verify interactions between frontend modules and backend APIs | Reusability, Robustness |
| End-to-End Tests | Selenium WebDriver | Simulate real user interactions across key flows | Usability, Compatibility |

---

## 1. Unit Testing (Vitest + React Testing Library)

### Purpose
Unit tests validate individual React pages, hooks, and services to ensure that logic and UI render correctly in isolation.

### Directory Structure
Our unit tests are co-located under `src/pages/__tests__` for page-level components and grouped by feature domain.

</code></pre>
<p>apps/jobboard-frontend/<br>
├── src/<br>
│   ├── pages/<br>
│   │   ├── <strong>__tests__</strong>/<br>
│   │   │   ├── auth/<br>
│   │   │   │   ├── LoginPage.test.tsx<br>
│   │   │   │   ├── RegisterPage.test.tsx<br>
│   │   │   │   └── ResetPasswordPage.test.tsx<br>
│   │   │   ├── profile/<br>
│   │   │   │   └── ProfilePage.test.tsx<br>
│   │   ├── services/<br>
│   │   │   └── profile.service.ts<br>
│   │   ├── test/<br>
│   │   │   ├── handlers.ts<br>
│   │   │   └── setup.ts</p>
<pre><code>
### Setup
1. Install dependencies:
   ```bash
   pnpm add -D vitest @testing-library/react @testing-library/jest-dom
</code></pre>
<ol start="2">
<li>
<p>Run tests:</p>
<pre><code class="language-bash">pnpm test
</code></pre>
</li>
<li>
<p>Configuration (<code inline="">vitest.config.ts</code>):</p>
<pre><code class="language-ts">export default {
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/pages/test/setup.ts'],
    coverage: { reporter: ['text', 'lcov'], lines: 80 },
  },
}
</code></pre>
</li>
<li>
<p>Mock API calls inside <code inline="">handlers.ts</code> using <code inline="">msw</code> (Mock Service Worker) for isolated testing.</p>
</li>
</ol>
<hr>
<h2>2. Integration Testing (M2W)</h2>
<h3>Purpose</h3>
<p>Integration tests verify that modules such as authentication, profile services, and API layers interact correctly.</p>
<h3>Setup</h3>
<ol>
<li>
<p>Install M2W:</p>
<pre><code class="language-bash">pnpm add -D m2w
</code></pre>
</li>
<li>
<p>Integration tests are placed under:</p>
<pre><code>apps/jobboard-frontend/src/pages/test/
</code></pre>
</li>
<li>
<p>Run integration tests:</p>
<pre><code class="language-bash">pnpm test:integration
</code></pre>
</li>
</ol>
<h3>Example Scenarios</h3>
<ul>
<li>
<p>Ensure profile data fetched from <code inline="">profile.service.ts</code> is correctly displayed in <code inline="">ProfilePage</code>.</p>
</li>
<li>
<p>Verify authentication pages correctly handle backend responses and redirects.</p>
</li>
<li>
<p>Check that form submissions trigger expected state updates and API calls.</p>
</li>
</ul>
<hr>
<h2>3. End-to-End Testing (Selenium)</h2>
<h3>Purpose</h3>
<p>E2E tests simulate real user workflows, ensuring system-level consistency from login to job application and mentorship interactions.</p>
<h3>Setup</h3>
<ol>
<li>
<p>Install Selenium:</p>
<pre><code class="language-bash">pnpm add -D selenium-webdriver chromedriver geckodriver
</code></pre>
</li>
<li>
<p>Create folder structure under the root:</p>
<pre><code>apps/jobboard-frontend/tests/e2e/selenium/
</code></pre>
</li>
<li>
<p>Example:</p>
<pre><code>tests/e2e/selenium/
 ├── login.test.js
 ├── jobApplication.test.js
 └── mentorship.test.js
</code></pre>
</li>
<li>
<p>Run tests:</p>
<pre><code class="language-bash">pnpm test:e2e
</code></pre>
</li>
<li>
<p>Example test file:</p>
<pre><code class="language-js">import { Builder, By, until } from 'selenium-webdriver'

const driver = await new Builder().forBrowser('chrome').build()
await driver.get('http://localhost:5173/login')
await driver.findElement(By.id('email')).sendKeys('user@example.com')
await driver.findElement(By.id('password')).sendKeys('password')
await driver.findElement(By.id('login-btn')).click()
await driver.wait(until.urlContains('/dashboard'), 5000)
await driver.quit()
</code></pre>
</li>
</ol>
<hr>
<h2>4. CI/CD Integration</h2>
<p>All tests are executed as part of the GitHub Actions CI pipeline.</p>

Step | Command | Description
-- | -- | --
Unit Tests | pnpm test | Runs Vitest suite
Integration Tests | pnpm test:integration | Runs M2W integration tests
E2E Tests | pnpm test:e2e | Runs Selenium tests in headless mode


<h3>Pre-commit Hook</h3>
<p>Before each commit, Husky enforces linting, type checks, and tests:</p>
<pre><code class="language-bash">pnpm lint &amp;&amp; pnpm type-check &amp;&amp; pnpm test
</code></pre>
<hr>
<h2>5. Testing Guidelines</h2>
<ul>
<li>
<p>Write unit tests for every page and component under <code inline="">src/pages/__tests__</code>.</p>
</li>
<li>
<p>Add integration tests for services and API interactions under <code inline="">src/pages/test/</code>.</p>
</li>
<li>
<p>Implement E2E tests for user journeys (login, job application, mentorship) as subissues linked to the Selenium setup task.</p>
</li>
<li>
<p>Maintain minimum 80% code coverage.</p>
</li>
<li>
<p>All new test cases must be referenced in their respective pull requests and linked to related issues.</p>
</li>
</ul>
<hr>
<h2>References</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-67b8c89189ec8191a32855b085a69a92-cmpe352/ROADMAP.md#8-testing-matrix">ROADMAP.md – Testing Matrix</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-67b8c89189ec8191a32855b085a69a92-cmpe352/requirements.pdf">Requirements Document – Section 2.4 Quality</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-67b8c89189ec8191a32855b085a69a92-cmpe352/issues/###">Issue: Set up End-to-End Testing Framework using Selenium</a></p>
</li>
</ul>
<pre><code>
---

This version reflects your **actual folder hierarchy** and test separation (unit in `__tests__`, integration in `test/`, future E2E in `/tests/e2e/selenium`) while staying compliant with your **CMPE352 deliverables** and the **requirements document**.
</code></pre></body></html><!--EndFragment-->
</body>
</html>Got it. Given your current structure under `apps/jobboard-frontend/src/pages/__tests__`, here’s how you can **update the wiki document** to accurately reflect your actual testing setup while keeping it consistent with your project organization and CMPE352 standards.

---

```markdown
# Frontend Testing Suite

This document describes the testing architecture, tools, and setup instructions for the frontend of the Ethical Job Board & Resume Mentorship platform. It explains how to run and extend unit, integration, and end-to-end (E2E) tests.

---

## Overview

The frontend testing suite ensures robustness, maintainability, and compliance with the Non-Functional Requirements (NFRs) defined in the Requirements Document.

| Test Level | Tool | Purpose | NFR Alignment |
|-------------|------|----------|----------------|
| Unit Tests | Vitest + React Testing Library | Validate individual components and pages | Maintainability, Robustness |
| Integration Tests | M2W | Verify interactions between frontend modules and backend APIs | Reusability, Robustness |
| End-to-End Tests | Selenium WebDriver | Simulate real user interactions across key flows | Usability, Compatibility |

---

## 1. Unit Testing (Vitest + React Testing Library)

### Purpose
Unit tests validate individual React pages, hooks, and services to ensure that logic and UI render correctly in isolation.

### Directory Structure
Our unit tests are co-located under `src/pages/__tests__` for page-level components and grouped by feature domain.

```

apps/jobboard-frontend/
├── src/
│   ├── pages/
│   │   ├── **tests**/
│   │   │   ├── auth/
│   │   │   │   ├── LoginPage.test.tsx
│   │   │   │   ├── RegisterPage.test.tsx
│   │   │   │   └── ResetPasswordPage.test.tsx
│   │   │   ├── profile/
│   │   │   │   └── ProfilePage.test.tsx
│   │   ├── services/
│   │   │   └── profile.service.ts
│   │   ├── test/
│   │   │   ├── handlers.ts
│   │   │   └── setup.ts

````

### Setup
1. Install dependencies:
   ```bash
   pnpm add -D vitest @testing-library/react @testing-library/jest-dom
````

2. Run tests:

   ```bash
   pnpm test
   ```
3. Configuration (`vitest.config.ts`):

   ```ts
   export default {
     test: {
       globals: true,
       environment: 'jsdom',
       setupFiles: ['./src/pages/test/setup.ts'],
       coverage: { reporter: ['text', 'lcov'], lines: 80 },
     },
   }
   ```
4. Mock API calls inside `handlers.ts` using `msw` (Mock Service Worker) for isolated testing.

---

## 2. Integration Testing (M2W)

### Purpose

Integration tests verify that modules such as authentication, profile services, and API layers interact correctly.

### Setup

1. Install M2W:

   ```bash
   pnpm add -D m2w
   ```
2. Integration tests are placed under:

   ```
   apps/jobboard-frontend/src/pages/test/
   ```
3. Run integration tests:

   ```bash
   pnpm test:integration
   ```

### Example Scenarios

* Ensure profile data fetched from `profile.service.ts` is correctly displayed in `ProfilePage`.
* Verify authentication pages correctly handle backend responses and redirects.
* Check that form submissions trigger expected state updates and API calls.

---

## 3. End-to-End Testing (Selenium)

### Purpose

E2E tests simulate real user workflows, ensuring system-level consistency from login to job application and mentorship interactions.

### Setup

1. Install Selenium:

   ```bash
   pnpm add -D selenium-webdriver chromedriver geckodriver
   ```

2. Create folder structure under the root:

   ```
   apps/jobboard-frontend/tests/e2e/selenium/
   ```

3. Example:

   ```
   tests/e2e/selenium/
    ├── login.test.js
    ├── jobApplication.test.js
    └── mentorship.test.js
   ```

4. Run tests:

   ```bash
   pnpm test:e2e
   ```

5. Example test file:

   ```js
   import { Builder, By, until } from 'selenium-webdriver'

   const driver = await new Builder().forBrowser('chrome').build()
   await driver.get('http://localhost:5173/login')
   await driver.findElement(By.id('email')).sendKeys('user@example.com')
   await driver.findElement(By.id('password')).sendKeys('password')
   await driver.findElement(By.id('login-btn')).click()
   await driver.wait(until.urlContains('/dashboard'), 5000)
   await driver.quit()
   ```

---

## 4. CI/CD Integration

All tests are executed as part of the GitHub Actions CI pipeline.

| Step              | Command                 | Description                          |
| ----------------- | ----------------------- | ------------------------------------ |
| Unit Tests        | `pnpm test`             | Runs Vitest suite                    |
| Integration Tests | `pnpm test:integration` | Runs M2W integration tests           |
| E2E Tests         | `pnpm test:e2e`         | Runs Selenium tests in headless mode |

### Pre-commit Hook

Before each commit, Husky enforces linting, type checks, and tests:

```bash
pnpm lint && pnpm type-check && pnpm test
```

---

## 5. Testing Guidelines

* Write unit tests for every page and component under `src/pages/__tests__`.
* Add integration tests for services and API interactions under `src/pages/test/`.
* Implement E2E tests for user journeys (login, job application, mentorship) as subissues linked to the Selenium setup task.
* Maintain minimum 80% code coverage.
* All new test cases must be referenced in their respective pull requests and linked to related issues.

