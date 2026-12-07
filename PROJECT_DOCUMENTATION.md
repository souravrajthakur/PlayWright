 # Playwright E2E Framework - Project and Test Documentation

## 1. Purpose

This repository is a TypeScript automation framework for validating web applications and API services. It combines browser testing, API testing, cross-browser execution, reports, CI/CD, failure notifications, and historical deployment of test reports.

The framework solves these practical problems:

- Running the same UI scenarios in multiple browsers.
- Running UI and API checks from one test repository.
- Using environment-specific application and API URLs.
- Producing readable HTML test reports instead of only raw console output.
- Running regression tests automatically on a schedule and manually from GitHub Actions.
- Preserving one Allure report per CI run.
- Uploading artifacts for failed test diagnosis.
- Creating a GitHub issue automatically when a test run fails.
- Sending an HTML email summary when email delivery is enabled.
- Separating test code from browser setup, page interactions, API setup, environment configuration, and CI orchestration.

## 2. Technology Stack

| Component | Purpose |
|---|---|
| Playwright Test | Test discovery, browser control, assertions, parallel execution, retries, traces, screenshots, and videos |
| TypeScript | Typed test and framework code |
| Chromium | Desktop Chrome browser coverage |
| Firefox | Firefox browser coverage |
| WebKit | Safari-compatible browser coverage |
| Allure Playwright | Converts Playwright results into Allure JSON and reporting metadata |
| Allure CLI | Generates a readable Allure HTML report |
| GitHub Actions | Manual and scheduled CI execution |
| GitHub Pages | Long-term hosting of generated Allure reports |
| SMTP/email action | Sends execution summaries and links |
| GitHub Issues API | Creates failure-tracking issues |

## 3. Repository Structure

```text
playwright-e2e-framework/
|-- .github/workflows/
|   |-- manualTrigger.yml
|   |-- scheduledTests.yml
|   `-- playwrightBasePipeline.yml
|-- src/
|   |-- tests/
|   |   |-- api.spec.ts
|   |   |-- example.spec.ts
|   |   `-- login.spec.ts
|   |-- pages/
|   |   |-- base.page.ts
|   |   |-- login.page.ts
|   |   `-- inventory.page.ts
|   `-- utils/
|       |-- api.client.ts
|       `-- env.config.ts
|-- allure-results/
|-- playwright-report/
|-- test-results/
|-- playwright.config.ts
|-- package.json
`-- PROJECT_DOCUMENTATION.md
```

## 4. Framework Entry Point

Playwright discovers tests using `testDir: ./src/tests` from [playwright.config.ts](./playwright.config.ts).

The configuration also controls:

- Test timeout: 30 seconds.
- Retries: one retry after an initial failure.
- Parallel mode: tests are fully parallel where Playwright can safely run them concurrently.
- Base URL: the UI URL selected from the environment configuration.
- Browser mode: headless.
- Screenshots: captured only for failed tests.
- Videos: retained only for failed tests.
- Traces: captured on the first retry.
- Reporters: list output, Playwright HTML report, and Allure report.
- Projects: Chromium, Firefox, and WebKit.

Every test in `src/tests` is run once for every configured browser project unless Playwright filtering or test-specific configuration changes the execution set. The API test does not open a browser page, but its Playwright request context is still executed for each project because it belongs to a project-based run.

## 5. Environment Configuration

Environment selection is implemented in [src/utils/env.config.ts](./src/utils/env.config.ts).

The `TEST_ENV` variable determines the configuration:

| TEST_ENV | UI base URL | API base URL |
|---|---|---|
| dev | https://www.saucedemo.com | https://reqres.in |
| staging | https://www.saucedemo.com | https://reqres.in |
| prod | https://www.saucedemo.com | https://reqres.in |

If `TEST_ENV` is missing, the framework defaults to `dev`.

If `TEST_ENV` contains a value outside `dev`, `staging`, or `prod`, `getEnvConfig()` throws an explicit error. This prevents the tests from continuing with an unknown or unintended environment.

Current local example:

```powershell
$env:TEST_ENV="staging"
npx playwright test
```

The current environment data is the same for all environments. The structure is ready for different URLs to be added later without changing test implementations.

## 6. Page Object Model

The framework uses page objects to keep selectors and interaction methods away from test specifications.

### 6.1 BasePage

[src/pages/base.page.ts](./src/pages/base.page.ts) defines shared page behavior:

- Stores the Playwright `Page`.
- Opens a relative or absolute path.
- Waits for a CSS locator to become visible.

`LoginPage` and future page objects can reuse this shared behavior.

### 6.2 LoginPage

[src/pages/login.page.ts](./src/pages/login.page.ts) represents the SauceDemo login page.

It owns:

- The username selector: `#user-name`.
- The password selector: `#password`.
- The login button selector: `#login-button`.
- The `login(username, password)` interaction.

The login flow fills both credentials and clicks the login button.

### 6.3 InventoryPage

[src/pages/inventory.page.ts](./src/pages/inventory.page.ts) represents the post-login inventory page.

It validates that `.inventory_list` is visible. This is the page-level success condition for the login scenario.

## 7. API Client

[src/utils/api.client.ts](./src/utils/api.client.ts) wraps Playwright's API request context.

The flow is:

1. Read the API base URL from `getEnvConfig()`.
2. Create a dedicated API request context.
3. Set a base URL for endpoint-relative requests.
4. Add an `x-api-key` header required by the external ReqRes service.
5. Send GET requests through `apiContext.get()`.
6. Dispose the API context after the test.

The API client separates endpoint invocation and HTTP context setup from API assertions in the test.

## 8. Test Suite

### 8.1 Login Test

Source: [src/tests/login.spec.ts](./src/tests/login.spec.ts)

Test name:

```text
Login Feature > User can login successfully
```

Allure metadata:

- Severity: critical
- Feature: Login
- Story: Valid User Login

Execution flow:

1. Create `LoginPage`.
2. Create `InventoryPage`.
3. Call `loginPage.navigate('/')`.
4. Resolve `/` against the `baseURL` in `playwright.config.ts`.
5. Open `https://www.saucedemo.com/`.
6. Enter `standard_user` into the username field.
7. Enter `secret_sauce` into the password field.
8. Click `#login-button`.
9. Wait for `.inventory_list` to become visible.
10. Pass only if the inventory page is visible after login.

What it verifies:

- The configured application URL can be reached.
- The login form accepts user input.
- Valid credentials are submitted.
- The login action completes.
- The application navigates successfully into its authenticated inventory state.
- The inventory list is rendered and visible.

What it does not currently verify:

- Invalid credentials.
- Empty username or password.
- Locked-out users.
- Logout.
- Inventory item behavior.
- Cart behavior.
- Checkout behavior.
- Unauthorized direct navigation.

### 8.2 Playwright Documentation Title Test

Source: [src/tests/example.spec.ts](./src/tests/example.spec.ts)

Test name:

```text
has title
```

Execution flow:

1. Navigate directly to `https://playwright.dev/`.
2. Read the browser document title.
3. Compare it against the regular expression `/Playwright/`.

What it verifies:

- The external Playwright website is reachable.
- The browser successfully completes navigation.
- The returned page title contains `Playwright`.

This is primarily a framework smoke test that confirms Playwright navigation and browser title assertions work. It does not test this repository's application.

### 8.3 Playwright Documentation Get Started Link Test

Source: [src/tests/example.spec.ts](./src/tests/example.spec.ts)

Test name:

```text
get started link
```

Execution flow:

1. Navigate to `https://playwright.dev/`.
2. Find a link whose accessible role/name is `Get started`.
3. Click the link.
4. Locate a heading whose role is `heading` and whose name is `Installation`.
5. Wait for that heading to be visible.

What it verifies:

- The external website exposes an accessible link named `Get started`.
- Clicking the link navigates or changes the page as expected.
- The Installation heading appears.
- Playwright locator, role-based locator, click, navigation, and visibility assertions work.

This is also an external smoke and framework capability test rather than an application regression test.

### 8.4 ReqRes GET Users API Test

Source: [src/tests/api.spec.ts](./src/tests/api.spec.ts)

Test name:

```text
API Tests - ReqRes > Validate GET users API
```

Execution flow:

1. Create `ApiClient`.
2. Initialize a Playwright API request context.
3. Use `https://reqres.in` as the base URL.
4. Add the configured ReqRes API key.
5. Send:

```text
GET https://reqres.in/api/users?page=2
```

6. Pass the response status/OK check.
7. Parse the JSON body.
8. Verify the returned `page` property equals `2`.
9. Dispose the API request context.

What it verifies:

- The API client can be initialized.
- The ReqRes endpoint is reachable.
- The API key header can be attached.
- Playwright receives a successful HTTP response.
- `response.ok()`-style behavior passes through `toBeOK()`.
- The endpoint returns valid JSON.
- The requested page parameter is reflected in the response body.

## 9. Cross-Browser Test Matrix

The project is configured with three browser projects:

| Project | Browser | Device profile |
|---|---|---|
| Chromium | Chromium | Desktop Chrome |
| Firefox | Firefox | Desktop Firefox |
| WebKit | WebKit | Desktop Safari |

Every test can therefore run in the browser matrix. During a standard run, the result is:

- 4 test cases.
- 3 browser project executions per test case.
- 12 browser/test combinations.

The API test is executed once in each project because project configuration applies to all test files, even though it does not launch a visible browser page.

## 10. Parallelism and Retries

[playwright.config.ts](./playwright.config.ts) enables:

- `fullyParallel: true`.
- `retries: 1`.

Parallel execution allows independent tests and browser projects to run concurrently. Retries give a failing test one additional attempt before Playwright records it as failed.

Benefits:

- Faster feedback.
- Better utilization of CI machines.
- Lower overall suite duration.
- Retry visibility through Playwright trace collection.

A test that passes on the retry is shown as passed, but the retry remains useful evidence that the initial attempt was unstable.

## 11. Failure Diagnostics

When a test fails:

- A screenshot is captured because `screenshot: only-on-failure` is enabled.
- A video is retained because `video: retain-on-failure` is enabled.
- A trace is captured on the first retry because `trace: on-first-retry` is enabled.
- Playwright writes raw failure artifacts under `test-results/`.
- Allure writes structured result JSON under `allure-results/`.
- List, HTML, and Allure reporters provide different views of the run.

Retries reduce immediate noise but do not eliminate persistent failures. A persistent failure results in the Playwright process being marked failed after all attempts are exhausted.

## 12. Local Execution Flow

### Step 1: Install Node dependencies

```powershell
npm install
```

This installs the Playwright test package, Allure integration, and Allure CLI dependencies from `package.json`.

### Step 2: Install Playwright browsers

```powershell
npx playwright install
```

This downloads Chromium, Firefox, and WebKit browser revisions for the local machine.

### Step 3: Run all tests

```powershell
npx playwright test
```

This:

1. Loads `playwright.config.ts`.
2. Reads `TEST_ENV`, defaulting to `dev`.
3. Discovers tests under `src/tests`.
4. Builds the Chromium, Firefox, and WebKit projects.
5. Starts tests with parallel workers.
6. Produces console, HTML, and Allure output.

### Step 4: Run a specific environment

```powershell
$env:TEST_ENV="staging"
npx playwright test
```

PowerShell requires the environment variable assignment to occur in the same shell session before Playwright starts.

### Step 5: Run one browser or test

```powershell
npx playwright test --project=Chromium
npx playwright test src/tests/login.spec.ts
npx playwright test src/tests/api.spec.ts --project=Chromium
```

### Step 6: Open the HTML report

```powershell
npx playwright show-report
```

### Step 7: Generate and open Allure

```powershell
npx allure generate ./allure-results --clean -o allure-report
npx allure open allure-report
```

## 13. Package Scripts

The [package.json](./package.json) scripts are:

| Script | Command | Purpose |
|---|---|---|
| `npm test` | `playwright test` | Run the complete local suite |
| `npm run test:allure` | `playwright test && allure generate ./allure-results --clean` | Run tests and generate Allure output |
| `npm run allure:open` | `allure open` | Open an existing Allure report |

## 14. Manual CI Flow

Source: [manualTrigger.yml](./.github/workflows/manualTrigger.yml)

The workflow is triggered through GitHub Actions `workflow_dispatch`.

The operator selects:

- `dev`
- `staging`
- `prod`

The workflow calls the reusable base pipeline with:

- Environment: selected value.
- Report name: API and UI Regression.
- Deployment folder: API_UI_Regression_Tests.
- Email enabled: true.
- Email title: Playwright API+UI Regression Test Report.
- Repository secrets: inherited.

## 15. Scheduled CI Flow

Source: [scheduledTests.yml](./.github/workflows/scheduledTests.yml)

The scheduled workflow runs with:

```text
30 0 * * *
```

This means 00:30 UTC every day. It invokes the reusable pipeline with:

- Environment: staging.
- Report name: API and UI Scheduled Regression.
- Deployment folder: API_UI_Regression_Sheduled_Tests.
- Email enabled: true.
- Repository secrets: inherited.

The scheduled flow provides daily staging regression feedback.

## 16. Reusable CI Pipeline Flow

Source: [playwrightBasePipeline.yml](./.github/workflows/playwrightBasePipeline.yml)

The pipeline is exposed as a reusable workflow with `workflow_call`.

### 16.1 Checkout and setup

1. Checkout the repository.
2. Set up Node.js 18.
3. Install locked dependencies with `npm ci`.
4. Install all Playwright browsers and Linux system dependencies using:

```text
npx playwright install --with-deps
```

### 16.2 Test execution

The pipeline sets `TEST_ENV` from the input and runs `npx playwright test`.

The test step uses `continue-on-error: true`, allowing reporting, deployment, notifications, issue creation, and cleanup to execute even after test failures.

The workflow outcome is converted into:

- `PASS` when the test step succeeds.
- `FAIL` when the test step fails.

### 16.3 Allure report creation

The pipeline:

1. Creates `allure-results` if needed.
2. Writes `environment.properties` with the selected environment.
3. Generates Allure HTML with:

```text
npx allure generate ./allure-results --clean -o allure-report
```

The report path follows:

```text
<environment>/playwright/<github.run_number>/
```

For example:

```text
staging/playwright/123/
```

### 16.4 GitHub Pages deployment

The report is copied to:

```text
deploy/<environment>/playwright/<github.run_number>/
```

It is published to the `gh-pages` branch using `keep_files: true`, preserving reports from older runs.

The GitHub Pages URL is constructed in the form:

```text
https://<owner>.github.io/<repository>/<environment>/playwright/<run-number>/
```

### 16.5 Report issue

When report generation succeeds, the pipeline creates a GitHub issue containing:

- The report name.
- The GitHub run number.
- A direct Allure report link.

This currently creates a report-link issue for successful report generation regardless of whether tests passed.

### 16.6 Artifact publishing

The pipeline uploads:

- `allure-report-folder`: generated Allure HTML.
- `failed-tests-list`: names of failed tests extracted from Allure JSON.

The Allure artifact is retained for one day. The failed-test artifact is retained for three days.

### 16.7 Failure issue creation

A separate `create-failure-issue` job runs when the test outcome is `FAIL`.

It:

1. Downloads the failed-test artifact.
2. Reads the test names.
3. Creates an issue through the GitHub REST API.
4. Applies the `automation bug` label.
5. Assigns the repository owner.

The issue identifies the scheduled workflow/run and lists failed test cases.

### 16.8 Email notification

The `send-email` job is enabled when:

- The pipeline is not cancelled or already in a failure state preventing the job.
- `SEND_EMAIL` is `true`.

It downloads the Allure report artifact and reads `widgets/summary.json` to calculate:

- Total tests.
- Passed tests.
- Failed tests.
- Skipped tests.
- Broken tests.
- Unknown tests.
- Pass percentage.
- Execution duration.
- Execution date/time.
- Environment.

It builds an HTML email containing:

- A doughnut chart.
- Test result counts.
- Environment.
- Execution date/time.
- Duration.
- Links to Allure and the GitHub Actions run.
- A failed-test table when failures exist.

SMTP settings are read from repository secrets. The recipients use `EMAIL_RECIPIENTS` when supplied or `REPORT_TO` otherwise.

### 16.9 Final workflow behavior

The pipeline also has a step that deliberately fails the final workflow if tests failed. This ensures a failed test run remains visible as failed in GitHub Actions even though earlier reporting steps were allowed to continue.

The cleanup job runs unconditionally at the end and removes the GitHub-hosted workspace.

## 17. Reporting Flow

The reporting chain is:

```text
Playwright test execution
  -> allure-results/*-result.json
  -> Allure HTML report
  -> GitHub Pages deployment
  -> Allure report artifact
  -> Email summary
  -> Failure issue
```

Playwright's HTML report is generated locally or in CI and is separate from Allure. Allure supplies the project-level historical report and CI notification data.

## 18. Complete Feature and Verification Matrix

| Area | Verified behavior |
|---|---|
| Browser launch | Chromium, Firefox, and WebKit start and execute tests |
| Page navigation | Relative and absolute URLs load |
| Page title | The Playwright documentation title contains `Playwright` |
| Role-based locator | A link named `Get started` is found and clicked |
| Heading visibility | The Installation heading becomes visible |
| Login form | Username and password fields accept credentials |
| Login action | The login button submits credentials |
| Post-login state | `.inventory_list` becomes visible |
| API context | A ReqRes API request context is initialized |
| API authentication header | `x-api-key` is attached |
| API response | The ReqRes endpoint responds successfully |
| API JSON | The returned body can be parsed |
| API pagination | `body.page` equals the requested page |
| Cross-browser | UI and API test combinations run in three browser projects |
| Parallelism | Tests can execute concurrently |
| Retry | A failed test receives one retry |
| Diagnostics | Failures generate traces, screenshots, and videos |
| Reporting | Results are available through list, HTML, and Allure reporters |
| CI environment | `TEST_ENV` selects dev, staging, or production configuration |
| Manual CI | GitHub Actions can be started with a selected environment |
| Scheduled CI | Staging tests run every day at 00:30 UTC |
| Historical reports | Allure reports are deployed per GitHub run |
| Failure tracking | Failed test names create issues |
| Notifications | HTML email summaries can be sent through SMTP |

## 19. Current Risks and Gaps

These observations describe the implementation as it exists today:

1. **External service dependency**: The API test depends on ReqRes availability, and the example/UI smoke tests depend on Playwright and SauceDemo availability.

2. **Hard-coded API key**: `ApiClient` contains an API key directly in source code. It should normally move to a GitHub secret or environment variable.

3. **No cleanup on assertion failure**: The API test calls `dispose()` only after assertions complete. If an assertion throws, the context may not be disposed. A `try/finally` block would be more robust.

4. **Environment URLs are not distinct**: Dev, staging, and prod currently use identical UI and API URLs.

5. **README environment mismatch**: The README mentions `qa`, but the actual code accepts only `dev`, `staging`, and `prod`.

6. **README structure mismatch**: The README describes `src/config/env.config.ts`, but the implementation is at `src/utils/env.config.ts`.

7. **Limited login coverage**: The suite checks only successful login, not invalid, locked, or missing credentials.

8. **External smoke tests**: The Playwright website tests validate public external content and may fail due to network or upstream website changes unrelated to this application.

9. **API execution across browser projects**: The API test runs in each project even though no browser is needed, multiplying API calls and report entries.

10. **Failure issue reliability**: The failure issue step stores failed test names from Allure JSON and should validate the generated issue response for API or permissions errors.

11. **Email failure behavior**: The email job may stop after one missing secret or SMTP delivery failure, affecting the completeness of notifications.

12. **CI Node version**: CI uses Node.js 18, while the local package may require newer versions depending on dependencies.

## 20. Recommended Future Improvements

- Move the ReqRes API key to environment secrets.
- Split browser UI projects from a no-browser API project.
- Add negative login tests.
- Add product search, sorting, cart, and checkout coverage.
- Add API status-code assertions for specific endpoint responses.
- Add response schema validation.
- Introduce an environment URL file or environment provider for real staging and production URLs.
- Add CI HTML test reports with current screenshots and traces.
- Add flaky-test tracking.
- Add visual regression tests.
- Add Docker execution for reproducible browser and system dependencies.
- Add Slack or Microsoft Teams notifications.
- Add test tags to split smoke, regression, and API suites.
- Add test sharding for larger suites.
- Add accessibility checks.

## 21. Summary

This project provides a reusable Playwright/TypeScript automation foundation that covers:

- Browser UI tests.
- API tests.
- Page Object Model structure.
- Environment switching.
- Chromium, Firefox, and WebKit execution.
- Parallel and retry behavior.
- Screenshots, videos, and traces.
- Allure and HTML reporting.
- Manual and scheduled GitHub Actions.
- GitHub Pages report hosting.
- Email summaries.
- Automatic failure issues.

At present, the suite proves the framework is operational, verifies SauceDemo login behavior, verifies a ReqRes paginated users endpoint, and checks basic behavior on the Playwright documentation website.
