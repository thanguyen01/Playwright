# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: playground-pom.spec.js >> @playground Playground - Authentication (POM) >> should reset login form
- Location: tests/playground-pom.spec.js:62:3

# Error details

```
Error: locator.click: Error: strict mode violation: getByRole('button', { name: 'Reset' }) resolved to 2 elements:
    1) <button type="reset" class="btn btn-danger" data-testid="reset-btn">Reset</button> aka getByTestId('reset-btn')
    2) <button class="btn btn-danger" id="reset-counter-btn" data-testid="reset-counter-btn">Reset</button> aka getByTestId('reset-counter-btn')

Call log:
  - waiting for getByRole('button', { name: 'Reset' })

```

# Page snapshot

```yaml
- generic [ref=e2]:
  - heading "🎯 Playwright Playground" [level=1] [ref=e3]
  - region "🔐 Login" [ref=e4]:
    - heading "🔐 Login" [level=2] [ref=e5]
    - form "Login form" [ref=e6]:
      - generic [ref=e7]: Username
      - textbox "Username" [ref=e8]:
        - /placeholder: Enter username
        - text: testuser
      - generic [ref=e9]: Password
      - textbox "Password" [active] [ref=e10]:
        - /placeholder: Enter password
        - text: testpass
      - button "Sign In" [ref=e11] [cursor=pointer]
      - button "Reset" [ref=e12] [cursor=pointer]
    - paragraph [ref=e13]:
      - generic [ref=e14]:
        - text: "💡 Default user:"
        - strong [ref=e15]: admin
        - text: /
        - strong [ref=e16]: admin123
  - region "🧮 Interactive Elements" [ref=e17]:
    - heading "🧮 Interactive Elements" [level=2] [ref=e18]
    - button "Increment" [ref=e19] [cursor=pointer]
    - button "Decrement" [ref=e20] [cursor=pointer]
    - button "Reset" [ref=e21] [cursor=pointer]
    - strong [ref=e22]: "0"
  - button "Open Modal" [ref=e23] [cursor=pointer]
  - region "📝 Form Elements" [ref=e24]:
    - heading "📝 Form Elements" [level=2] [ref=e25]
    - generic [ref=e26]:
      - generic [ref=e27]: Full Name
      - textbox "Full Name" [ref=e28]
      - generic [ref=e29]: Email
      - textbox "Email" [ref=e30]
      - generic [ref=e31]: Department
      - combobox "Department" [ref=e32]:
        - option "Select" [selected]
        - option "Engineering"
        - option "Marketing"
        - option "Sales"
      - generic [ref=e33]:
        - checkbox "Terms" [ref=e34]
        - text: Terms
      - generic [ref=e35]:
        - checkbox "Newsletter" [ref=e36]
        - text: Newsletter
      - generic [ref=e37]:
        - radio "High priority" [ref=e38]
        - text: High priority
      - generic [ref=e39]:
        - radio "Medium priority" [ref=e40]
        - text: Medium priority
      - generic [ref=e41]: Notes
      - textbox "Notes" [ref=e42]
      - button "Submit" [ref=e43] [cursor=pointer]
```

# Test source

```ts
  1   | import { BasePage } from './base.page.js';
  2   | import { expect } from '@playwright/test';
  3   | 
  4   | export class PlaygroundPage extends BasePage {
  5   |   constructor(page) {
  6   |     super(page);
  7   |     
  8   |     // Login Card
  9   |     this.loginCard = page.locator('#login-card');
  10  |     this.usernameInput = page.getByLabel('Username');
  11  |     this.passwordInput = page.getByLabel('Password');
  12  |     this.loginBtn = page.getByRole('button', { name: 'Sign In' });
  13  |     this.resetBtn = page.getByRole('button', { name: 'Reset' });
  14  |     this.usernameError = page.locator('#username-error');
  15  |     this.passwordError = page.locator('#password-error');
  16  |     this.loginAlert = page.locator('#login-alert');
  17  | 
  18  |     // Logged In Content
  19  |     this.loggedInContent = page.locator('#logged-in-content');
  20  |     this.currentUserLabel = page.locator('#current-user');
  21  |     this.logoutBtn = page.getByRole('button', { name: 'Logout' });
  22  | 
  23  |     // Employee Management
  24  |     this.empNameInput = page.locator('[data-testid="emp-name-input"]');
  25  |     this.empDepartmentSelect = page.locator('[data-testid="emp-department-select"]');
  26  |     this.empStatusSelect = page.locator('[data-testid="emp-status-select"]');
  27  |     this.addEmployeeBtn = page.getByRole('button', { name: 'Add Employee' });
  28  |     this.searchInput = page.getByPlaceholder('Search employees...');
  29  |     this.searchBtn = page.getByRole('button', { name: 'Search' });
  30  |     this.refreshBtn = page.getByRole('button', { name: 'Refresh' });
  31  |     this.employeesTable = page.getByRole('table');
  32  |     this.employeeAlert = page.locator('#employee-alert');
  33  | 
  34  |     // API Testing
  35  |     this.apiEndpointSelect = page.locator('[data-testid="api-endpoint-select"]');
  36  |     this.apiCallBtn = page.getByRole('button', { name: 'Call API' });
  37  |     this.apiResponse = page.locator('#api-response');
  38  |     this.apiAlert = page.locator('#api-alert');
  39  |   }
  40  | 
  41  |   async goto() {
  42  |     const PLAYGROUND_URL = 'file://' + process.cwd() + '/public/playground.html';
  43  |     await this.page.goto(PLAYGROUND_URL);
  44  |   }
  45  | 
  46  |   async login(username, password) {
  47  |     await this.usernameInput.fill(username);
  48  |     await this.passwordInput.fill(password);
  49  |     await this.loginBtn.click();
  50  |   }
  51  | 
  52  |   async logout() {
  53  |     await this.logoutBtn.click();
  54  |   }
  55  | 
  56  |   async fillLoginForm(username, password) {
  57  |     await this.usernameInput.fill(username);
  58  |     await this.passwordInput.fill(password);
  59  |   }
  60  | 
  61  |   async resetLoginForm() {
> 62  |     await this.resetBtn.click();
      |                         ^ Error: locator.click: Error: strict mode violation: getByRole('button', { name: 'Reset' }) resolved to 2 elements:
  63  |   }
  64  | 
  65  |   // Employee Actions
  66  |   async addEmployee(name, department, status) {
  67  |     await this.empNameInput.fill(name);
  68  |     await this.empDepartmentSelect.selectOption(department);
  69  |     await this.empStatusSelect.selectOption(status);
  70  |     await this.addEmployeeBtn.click();
  71  |   }
  72  | 
  73  |   async deleteEmployee(id) {
  74  |     await this.page.locator(`[data-testid="delete-btn-${id}"]`).click();
  75  |   }
  76  | 
  77  |   async editEmployee(id) {
  78  |     await this.page.locator(`[data-testid="edit-btn-${id}"]`).click();
  79  |   }
  80  | 
  81  |   async searchEmployees(searchTerm) {
  82  |     await this.searchInput.fill(searchTerm);
  83  |     await this.searchBtn.click();
  84  |   }
  85  | 
  86  |   async refreshEmployees() {
  87  |     await this.refreshBtn.click();
  88  |   }
  89  | 
  90  |   // API Actions
  91  |   async callAPI(endpoint) {
  92  |     await this.apiEndpointSelect.selectOption(endpoint);
  93  |     await this.apiCallBtn.click();
  94  |   }
  95  | 
  96  |   // Assertions
  97  |   async expectLoggedIn() {
  98  |     await expect(this.loggedInContent).toBeVisible();
  99  |   }
  100 | 
  101 |   async expectLoggedOut() {
  102 |     await expect(this.loginCard).toBeVisible();
  103 |     await expect(this.loggedInContent).not.toBeVisible();
  104 |   }
  105 | 
  106 |   async expectUserLoggedIn(username) {
  107 |     await expect(this.currentUserLabel).toHaveText(username);
  108 |   }
  109 | 
  110 |   async expectLoginSuccess(message = 'Login successful') {
  111 |     await expect(this.loginAlert).toBeVisible();
  112 |     await expect(this.loginAlert).toContainText(message);
  113 |   }
  114 | 
  115 |   async expectLoginError(message = 'Invalid credentials') {
  116 |     await expect(this.loginAlert).toBeVisible();
  117 |     await expect(this.loginAlert).toContainText(message);
  118 |   }
  119 | 
  120 |   async expectUsernameError() {
  121 |     await expect(this.usernameError).toBeVisible();
  122 |   }
  123 | 
  124 |   async expectPasswordError() {
  125 |     await expect(this.passwordError).toBeVisible();
  126 |   }
  127 | 
  128 |   async expectEmployeeAdded(name) {
  129 |     await expect(this.employeeAlert).toContainText(`${name}" added successfully`);
  130 |   }
  131 | 
  132 |   async expectEmployeeDeleted(name) {
  133 |     await expect(this.employeeAlert).toContainText(`${name}" deleted`);
  134 |   }
  135 | 
  136 |   async expectEmployeeRow(id, name) {
  137 |     const row = this.page.locator(`[data-testid="employee-row-${id}"]`);
  138 |     await expect(row).toBeVisible();
  139 |     await expect(row).toContainText(name);
  140 |   }
  141 | 
  142 |   async expectEmployeeRowNotVisible(id) {
  143 |     await expect(this.page.locator(`[data-testid="employee-row-${id}"]`)).not.toBeVisible();
  144 |   }
  145 | 
  146 |   async expectAPIResponseContains(text) {
  147 |     await expect(this.apiResponse).toContainText(text);
  148 |   }
  149 | }
  150 | 
  151 | export default PlaygroundPage;
  152 | 
```