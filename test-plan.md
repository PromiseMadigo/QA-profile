# Test Plan — SauceDemo

## 1. Objective
To validate the core login and checkout functionality of SauceDemo, identify defects, and document them following industry-standard QA practices.

## 2. Scope

### In Scope
- Login functionality (valid/invalid credentials, locked accounts, empty fields, case sensitivity)
- Checkout flow (adding items to cart, entering shipping info, order completion)

### Out of Scope
- Performance/load testing
- Security penetration testing
- Cross-browser/device compatibility (noted as a future improvement)

## 3. Test Approach
- **Type:** Manual, black-box testing
- **Technique:** Equivalence partitioning, boundary value analysis, exploratory testing
- **Environment:** Chrome browser, desktop, https://www.saucedemo.com

## 4. Entry Criteria
- Application is accessible and login page loads correctly

## 5. Exit Criteria
- All planned test cases executed
- All identified defects logged with reproduction steps

## 6. Test Deliverables
- Test cases (`test-cases/`)
- Bug reports (`bug-reports/`)
- Test summary report (`test-summary-report.md`)

## 7. Risks & Assumptions
- Assumes `standard_user` represents expected "correct" behavior
- `problem_user` and `error_user` are assumed to be intentionally buggy accounts for practice
