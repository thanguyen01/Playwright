# Playwright Test Automation Framework - Project Breakdown

**Project:** `/Users/thanh/github/playwright`  
**Framework:** Playwright with Node.js ES Modules  
**Status:** ✅ Functional (UI tests passing, API tests not configured)

---

## 1. Project Structure

```
playwright/
├── .auth/                           # Authentication storage (auto-generated)
│   └── user.json                   # Session state for logged-in users
├── .github/
│   ├── agents/                     # OpenClaw agents for test generation/healing
│   │   ├── playwright-test-generator.agent.md
│   │   ├── playwright-test-healer.agent.md
│   │   └── playwright-test-planner.agent.md
│   └── workflows/                  # CI/CD pipelines (GitHub Actions)
├── .vscode/                         # IDE configuration
│   ├── mcp.json                    # Model Context Protocol config
│   └── settings.json               # VS Code settings
├── pages/                           # Page Object Model pattern
│   ├── base.page.js                # Base class with shared methods
│   ├── home.page.js                # Home page object
│   └── login.page.js               # Login page object
├── tests/                           # Test specifications
│   ├── api.spec.js                 # API tests (⚠️ currently broken)
│   ├── example.spec.js             # UI tests (✅ all passing)
│   ├── fixtures.js                 # Custom test fixtures
│   └── seed.spec.ts                # Test data seeding (TypeScript)
├── utils/                           # Utility functions
│   └── APIClient.js                # API helper for HTTP requests
├── test-data/                       # Test data files
│   └── users.json                  # User credentials for testing
├── specs/                           # Spec/behavior documentation
│   └── README.md
├── prompts/                         # AI prompts for test generation
│   └── playwright-manual-test-report.md
├── manual-tests/                    # Manual test documentation
│   └── login-test-case.md
├── allure-results/                  # Test results (raw data)
├── allure-report/                   # Allure HTML report (generated)
├── playwright-report/               # Playwright HTML report (generated)
├── test-results/                    # JUnit XML results
├── playwright.config.js             # Main Playwright configuration
├── package.json                     # Dependencies & scripts
├── package-lock.json                # Locked dependency versions
├── README.md                        # Framework documentation
└── .env.example                     # Environment variables template
```

---

## 2. Core Configuration

### playwright.config.js

**Base URL:** `http://eaapp.somee.com` (default, can override with `BASE_URL` env var)

**Key Settings:**
- **Test Directory:** `./tests`
- **Test Pattern:** `**/*.spec.js`
- **Parallelization:** Fully parallel locally, 1 worker in CI
- **Retries:** 0 locally, 2 in CI
- **Timeout:** 30 seconds per test, 5 seconds for assertions
- **CI Mode:** Detected via `CI` environment variable

**Reporters Configured:**
1. **HTML Report** → `playwright-report/`
2. **JUnit XML** → `test-results/junit.xml`
3. **Allure Report** → `allure-results/`

**Multi-Browser Support:**
- Chromium (Chrome/Edge)
- Firefox
- WebKit (Safari)

**Artifacts on Failure:**
- Screenshots (only on failure)
- Videos (retained on failure)
- Traces (on first retry)

---

## 3. Test Suites

### ✅ **UI Tests** (WORKING)
**File:** `tests/example.spec.js`

**Test Structure:**
- **Home Page Tests** (4 tests × 3 browsers = 12 total)
  - ✅ Has correct title
  - ✅ Login nav link navigates to login page
  - ✅ Register nav link navigates to register page
  - ✅ View Employees hero button navigates to employees page

- **Login Page Tests** (3 tests × 3 browsers = 9 total)
  - ✅ Has correct title
  - ✅ Valid user can log in
  - ✅ Invalid credentials show validation errors

**Latest Run Results:** 21/21 passing (11 seconds)

---

### ❌ **API Tests** (BROKEN - NOT CONFIGURED)
**File:** `tests/api.spec.js`

**Issues:**
- User API tests fail with assertion errors
- "should get user list via API" — assertion failures
- "should get specific user via API" — assertion failures
- Missing/incorrect API endpoints
- Response validation failing (likely 404s or empty responses)
- Timeout issues in historical runs (30s limit)

**Status:** ⚠️ **Skipped** — Not ready for production, requires investigation

---

## 4. Page Object Model

### BaseP age (`pages/base.page.js`)
```javascript
- navigate(url)           // Go to a URL
- page                    // Playwright Page object
```

### HomePage (`pages/home.page.js`)
- `goto()` — Navigate to home page
- `clickLogin()` — Click login link
- `clickRegister()` — Click register link
- `clickViewEmployees()` — Click "View Employees" button

### LoginPage (`pages/login.page.js`)
- `goto()` — Navigate to login page
- `login(username, password)` — Enter credentials and submit
- `signInButton` — Sign-in button locator
- `usernameError` — Username validation error locator
- `passwordError` — Password validation error locator

---

## 5. Test Fixtures & Custom Utilities

### Custom Fixtures (`tests/fixtures.js`)
- Extends Playwright's built-in fixtures
- Provides page objects:
  - `homePage` → HomePage instance
  - `loginPage` → LoginPage instance
- Automatically available in all tests

### APIClient (`utils/APIClient.js`)
- Wrapper for HTTP requests
- Methods: GET, POST, PUT, DELETE, PATCH, HEAD
- Used in API tests (currently broken)

---

## 6. Test Data

### Test Users (`test-data/users.json`)
```json
{
  "validUser": {
    "username": "admin",
    "password": "password"
  },
  "invalidUser": {...}
}
```

---

## 7. CI/CD & Agents

### GitHub Actions Agents (`.github/agents/`)
- **playwright-test-generator.agent.md** — Auto-generate test specs
- **playwright-test-planner.agent.md** — Plan test scenarios
- **playwright-test-healer.agent.md** — Fix failing tests

These are OpenClaw integration points for AI-driven test development.

---

## 8. Reporting & Artifacts

### Available Reports

| Report Type | Location | Command |
|---|---|---|
| **HTML (Playwright)** | `playwright-report/` | `npm run test:report` |
| **Allure** | `allure-report/` | `npm run report:allure:open` |
| **JUnit XML** | `test-results/junit.xml` | Auto-generated |

**Test Results Storage:**
- Allure results (raw) → `allure-results/` (includes screenshots, videos)
- Test traces → `allure-results/` (for debugging)

---

## 9. NPM Scripts (Available Commands)

### Run Tests
```bash
npm test                          # All tests (parallel)
npm run test:headed              # Open browser while testing
npm run test:ui                  # Interactive UI mode
npm run test:debug               # Debug mode (inspector)
npm run test:serial              # Run sequentially (no parallelization)
```

### Filter Tests by Tag
```bash
npm run test:smoke               # @smoke tests
npm run test:regression          # @regression tests
npm run test:critical            # @critical tests
```

### Test by Browser
```bash
npm run test:chrome              # Chromium only
npm run test:firefox             # Firefox only
npm run test:webkit              # WebKit only
```

### Reports
```bash
npm run test:report              # Open Playwright HTML report
npm run report:allure            # Generate Allure report
npm run report:allure:open       # Generate and open Allure report
```

### Cleanup
```bash
npm run clean                    # Remove test results & reports
npm run clean:all                # Remove everything (incl. node_modules)
```

---

## 10. Dependencies

### Dev Dependencies (from package.json)
- **@playwright/test** ^1.59.1 — Main test framework
- **dotenv** ^16.3.1 — Environment variable management
- **allure-commandline** ^2.41.0 — Allure report CLI
- **allure-playwright** ^3.8.0 — Allure report integration
- **@types/node** ^20.10.0 — Node.js type definitions

---

## 11. What's Working ✅

1. **UI Test Automation**
   - Page navigation tests (all 21 passing)
   - Multi-browser execution (Chrome, Firefox, Safari)
   - Custom page objects with clean separation

2. **Parallel Execution**
   - All 3 browsers run in parallel
   - Tests complete in ~12 seconds

3. **Reporting**
   - HTML reports with screenshots/videos
   - Allure integration with detailed metrics
   - JUnit XML for CI/CD systems

4. **Test Data Management**
   - JSON-based test data
   - User credentials configured

5. **Page Object Model**
   - Clean, maintainable structure
   - Reusable page methods

---

## 12. What's Broken ❌

1. **API Tests** (`tests/api.spec.js`)
   - 8+ API test cases failing
   - Issue: Assertions failing (likely bad endpoints or responses)
   - Status: Requires investigation & fix (marked to skip for now)

2. **Test Execution Timeouts** (in history)
   - Some dashboard/login tests timing out at 30s
   - Likely caused by slow page loads or missing elements

3. **Missing Configuration**
   - `.env` file not present (using defaults)
   - Some API credentials may not be set

---

## 13. Project Health Summary

| Aspect | Status | Notes |
|---|---|---|
| **UI Tests** | ✅ 100% Pass (21/21) | All navigation tests working |
| **API Tests** | ❌ Broken | Requires API endpoint investigation |
| **Page Objects** | ✅ Well Structured | Clean POM pattern |
| **Reporting** | ✅ Full Coverage | HTML, Allure, JUnit configured |
| **CI/CD Ready** | ⚠️ Partial | GitHub Actions configured but API tests failing |
| **Code Quality** | ✅ Good | ES Modules, fixtures, utilities |

---

## 14. Next Steps for You

1. **Investigate API Tests**
   - Check if `/api/users` endpoint is correct
   - Verify API server is running
   - Check credentials in `.env`

2. **Enable/Disable Test Suites**
   - Current: API tests skipped, UI tests run
   - Consider adding more UI test coverage

3. **Set Up CI/CD**
   - GitHub Actions workflow ready (`.github/workflows/`)
   - Just need to configure secrets for API keys

4. **Test Data Seeding**
   - `tests/seed.spec.ts` exists but not fully integrated
   - Could automate test data setup before runs

5. **Performance Monitoring**
   - Track test execution times
   - Use Allure trends for regression analysis

---

**Generated:** 2026-05-27 08:40 CDT  
**Analysis:** OpenClaw Optimus
