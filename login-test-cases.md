# Test Cases — Login Feature

| Test ID | Title | Preconditions | Steps | Test Data | Expected Result | Actual Result | Status |
|---------|-------|---------------|-------|-----------|------------------|----------------|--------|
| TC-01 | Valid login | On login page | 1. Enter username 2. Enter password 3. Click Login | `standard_user` / `secret_sauce` | User is redirected to Products page | | Pending |
| TC-02 | Invalid password | On login page | 1. Enter valid username 2. Enter wrong password 3. Click Login | `standard_user` / `wrong_pass` | Error message shown, login rejected | | Pending |
| TC-03 | Empty fields | On login page | 1. Leave both fields blank 2. Click Login | (blank) / (blank) | Validation message: "Username is required" | | Pending |
| TC-04 | Locked out user | On login page | 1. Enter locked account username 2. Enter password 3. Click Login | `locked_out_user` / `secret_sauce` | Error message stating account is locked | | Pending |
| TC-05 | Case sensitivity check | On login page | 1. Enter username in different case 2. Enter correct password 3. Click Login | `Standard_User` / `secret_sauce` | Login fails (username should be case-sensitive) | | Pending |
| TC-06 | SQL injection attempt | On login page | 1. Enter `' OR '1'='1` as username 2. Enter any password 3. Click Login | `' OR '1'='1` / `anything` | Login rejected, no unexpected access or error exposure | | Pending |
| TC-07 | Username only, no password | On login page | 1. Enter valid username 2. Leave password blank 3. Click Login | `standard_user` / (blank) | Validation message: "Password is required" | | Pending |
| TC-08 | Problem user visual check | On login page | 1. Log in as `problem_user` 2. Observe product images | `problem_user` / `secret_sauce` | Images should load correctly for each product | | Pending |

## Notes
- "Actual Result" and "Status" columns should be filled in during execution.
- Status values: `Pass`, `Fail`, `Blocked`, `Pending`
