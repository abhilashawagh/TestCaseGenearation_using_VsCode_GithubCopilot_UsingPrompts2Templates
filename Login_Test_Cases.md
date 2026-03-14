# Login Feature Test Cases

| TID | Category | Description | Pre-conditions | Steps | Expected | Priority |
|---|---|---|---|---|---|---|
| TC-001 | Functional (Happy Path) | Successful login with valid email and password | User has registered account with valid credentials | 1) Go to login page 2) Enter valid email 3) Enter valid password 4) Click Submit | User is redirected to dashboard | High |
| TC-002 | Functional | Forgot password flow sends reset instructions | Registered user exists | 1) Go to login page 2) Click Forgot Password 3) Enter registered email 4) Submit reset request | System sends password reset instructions (email process initiated) | Medium |
| TC-003 | Functional | Create free account link navigates to registration | On login page | 1) Click Create Free Account | User is redirected to registration page | Medium |
| TC-004 | Validation | Invalid email format shows validation | Login page loaded | 1) Enter 'user-at-example.com' in Email 2) Enter any password 3) Click Submit | Validation error shown for invalid email format | High |
| TC-005 | Validation | Empty password shows validation error | Login page loaded | 1) Enter valid email 2) Leave password empty 3) Click Submit | Validation error shown for empty password | High |
| TC-006 | Negative | Wrong credentials show authentication failure | User exists with different password | 1) Enter valid email 2) Enter wrong password 3) Click Submit | Authentication failure error shown, no dashboard redirect | High |
| TC-007 | Edge | Empty email and password fields show validation | Login page loaded | 1) Leave email empty 2) Leave password empty 3) Click Submit | Validation message shown for required fields | High |
| TC-008 | Boundary | Very long email field input is handled | Login page loaded | 1) Enter 300-character email 2) Enter valid password 3) Click Submit | System either shows validation/limit error or handles gracefully without crash | Medium |
| TC-009 | Security | Password masked in UI | Login page loaded | 1) Enter password characters | Password text appears masked (dots/bullets) | High |
| TC-010 | Security | Prevent SQL injection pattern in email/password inputs | Login page loaded | 1) Enter "'; DROP TABLE users;--" in email 2) Enter valid password 3) Click Submit | System rejects input and does not crash / no SQL injection behavior | High |
| TC-011 | Security | Brute-force protection behavior (lock/block after repeated failures) | Registered user exists | 1) Attempt login with wrong password repeatedly (5+ times) | System applies brute-force mitigation (account lock, captcha, etc.) | Medium |
| TC-012 | Non-functional | Login page availability check | App accessible | 1) Open login page | Login page loads successfully | Medium |
| TC-013 | Non-functional | Response time check (acceptable) | App accessible | 1) Perform login with valid creds | Response time is acceptable (per product expectation) | Medium |

> ⚠️ Error messages are unspecified in the PRD, so expected outcomes assert the presence of validation/error feedback without exact text.
