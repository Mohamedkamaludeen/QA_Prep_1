# 📝 Test Case Template

> Master template for writing effective test cases

---

## Quick Reference Format

```
Test Case ID: TC_[Module]_[Number]
Title: [Action] [Object] [Condition]
Priority: High/Medium/Low
Type: Positive/Negative/Boundary/Edge

Preconditions:
- [What must be true before test starts]

Test Steps:
1. [Action verb] [Object] [Details]
2. [Action verb] [Object] [Details]
3. [Action verb] [Object] [Details]

Test Data:
- [Specific values to use]

Expected Result:
- [What should happen - be specific]

Actual Result:
- [Fill during execution]

Status: Pass/Fail/Blocked/Skipped
```

---

## Detailed Test Case Template

### Header Information

| Field | Value | Guidelines |
|-------|-------|------------|
| **Test Case ID** | TC_[Module]_[###] | Unique identifier (e.g., TC_LOGIN_001) |
| **Test Case Title** | | Clear, concise description of what's being tested |
| **Module/Feature** | | Which part of application |
| **Test Type** | Functional / Integration / Regression / Smoke | Type of test |
| **Priority** | High / Medium / Low | Importance for testing |
| **Severity** | Critical / Major / Minor | Impact if this fails |
| **Author** | | Test case creator |
| **Created Date** | | DD/MM/YYYY |
| **Last Updated** | | DD/MM/YYYY |
| **Requirement ID** | | Linked requirement (for RTM) |

---

### Test Case Body

#### Preconditions
*What must be in place before this test can run?*

```
Example:
- User is registered in the system
- User is on the login page
- Valid credentials: testuser@email.com / Password123!
- Browser: Chrome v120+
```

#### Test Steps

| Step # | Action | Expected Result |
|--------|--------|-----------------|
| 1 | [Do what?] | [What should happen?] |
| 2 | [Do what?] | [What should happen?] |
| 3 | [Do what?] | [What should happen?] |

#### Test Data

| Data Item | Value | Notes |
|-----------|-------|-------|
| | | |

#### Expected Result
*Final outcome when all steps complete successfully*

```
Example:
- User is redirected to dashboard
- Welcome message displays: "Welcome, [Username]!"
- Session is created (visible in browser dev tools)
```

#### Postconditions
*What state should the system be in after test?*

```
Example:
- User is logged in
- Session token is generated
- Login timestamp is recorded in database
```

---

## Complete Example: Login Test Case

### TC_LOGIN_001: Valid Login with Correct Credentials

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_001 |
| **Title** | Verify successful login with valid email and password |
| **Module** | User Authentication - Login |
| **Test Type** | Functional |
| **Priority** | High |
| **Severity** | Critical |
| **Author** | [Your Name] |
| **Created Date** | 01/01/2024 |
| **Requirement ID** | REQ_AUTH_001 |

#### Preconditions
- User account exists: testuser@email.com / Password123!
- User is not currently logged in
- Browser is open on login page: https://app.example.com/login
- Internet connection is stable

#### Test Steps

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Navigate to login page | Login page loads with email and password fields visible |
| 2 | Enter email: testuser@email.com | Email is displayed in the email field |
| 3 | Enter password: Password123! | Password is masked (shown as dots) |
| 4 | Click "Login" button | Button shows loading state |
| 5 | Wait for response | User is redirected to dashboard page |

#### Test Data

| Field | Value |
|-------|-------|
| Email | testuser@email.com |
| Password | Password123! |

#### Expected Result
- User is successfully authenticated
- User is redirected to dashboard (URL: /dashboard)
- Welcome message displays: "Welcome, Test User!"
- User profile icon appears in navigation

#### Postconditions
- User session is active
- Login audit log is created

#### Actual Result
*[To be filled during execution]*

#### Status
- [ ] Pass
- [ ] Fail
- [ ] Blocked
- [ ] Skipped

#### Notes/Comments
*[Add observations during execution]*

---

## More Examples

### TC_LOGIN_002: Login with Invalid Password (Negative)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_002 |
| **Title** | Verify error message when logging in with incorrect password |
| **Module** | User Authentication - Login |
| **Test Type** | Negative |
| **Priority** | High |

#### Preconditions
- User account exists: testuser@email.com
- User is on login page

#### Test Steps

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter email: testuser@email.com | Email appears in field |
| 2 | Enter password: WrongPassword | Password is masked |
| 3 | Click "Login" button | Button shows loading |
| 4 | Observe response | Error message displays |

#### Test Data
| Field | Value |
|-------|-------|
| Email | testuser@email.com |
| Password | WrongPassword (incorrect) |

#### Expected Result
- Login fails
- Error message: "Invalid email or password. Please try again."
- User remains on login page
- Password field is cleared
- No session is created

---

### TC_LOGIN_003: Login with Empty Fields (Boundary)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_003 |
| **Title** | Verify validation when submitting empty login form |
| **Module** | User Authentication - Login |
| **Test Type** | Boundary |
| **Priority** | Medium |

#### Preconditions
- User is on login page
- Both fields are empty

#### Test Steps

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Leave email field empty | Field shows placeholder |
| 2 | Leave password field empty | Field shows placeholder |
| 3 | Click "Login" button | Validation triggers |

#### Expected Result
- Login button may be disabled OR
- Validation error: "Email is required"
- Validation error: "Password is required"
- No API call is made

---

### TC_LOGIN_004: SQL Injection Prevention (Security)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_004 |
| **Title** | Verify system prevents SQL injection in login |
| **Module** | User Authentication - Login |
| **Test Type** | Security |
| **Priority** | Critical |

#### Preconditions
- User is on login page

#### Test Steps

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter email: `' OR '1'='1` | Input accepted in field |
| 2 | Enter password: `' OR '1'='1` | Input accepted |
| 3 | Click "Login" button | Submit form |
| 4 | Observe response | Injection blocked |

#### Expected Result
- Login fails with standard error message
- NO unauthorized access granted
- Input is sanitized/escaped
- Security log entry created (optional)

---

## Test Case Writing Best Practices

### ✅ DO

1. **Use action verbs**: Click, Enter, Navigate, Verify, Select
2. **Be specific**: "Enter 'John123'" not "Enter username"
3. **One action per step**: Makes debugging easier
4. **Include exact test data**: No ambiguity
5. **Write clear expected results**: What exactly should happen?
6. **Cover positive AND negative**: Both success and failure paths
7. **Link to requirements**: Enable traceability

### ❌ DON'T

1. **Don't be vague**: "Test login" → "Verify login with valid credentials"
2. **Don't combine scenarios**: One test case = one scenario
3. **Don't assume knowledge**: Write for someone new
4. **Don't skip preconditions**: State all dependencies
5. **Don't use "should work"**: Specify exactly what "work" means

---

## Action Verbs for Test Steps

| Category | Verbs |
|----------|-------|
| **Navigation** | Navigate, Open, Go to, Access, Launch |
| **Input** | Enter, Type, Input, Provide, Fill in |
| **Action** | Click, Press, Select, Choose, Check, Uncheck |
| **Verification** | Verify, Confirm, Validate, Check, Assert |
| **Wait** | Wait for, Allow time for |
| **System** | Observe, Note, Record, Capture |

---

## Test Type Coverage

For comprehensive testing, include:

| Type | Count | Examples |
|------|-------|----------|
| **Positive** | 30-40% | Valid inputs, happy path |
| **Negative** | 30-40% | Invalid inputs, error handling |
| **Boundary** | 15-20% | Min/max values, limits |
| **Edge Cases** | 10-15% | Unusual but valid scenarios |

---

## Interview Tips

### Common Questions About Test Cases:

**Q: "How do you write a test case?"**
> "I start by understanding the requirement, then identify positive and negative scenarios. For each scenario, I document preconditions, clear steps with expected results, and link it to the requirement for traceability."

**Q: "What makes a good test case?"**
> "A good test case is clear, reproducible, and has one specific objective. It should have explicit preconditions, step-by-step actions, specific test data, and measurable expected results."

**Q: "How many test cases for a login page?"**
> "For a basic login, I'd write 15-20 test cases covering:
> - Valid login (1-2 cases)
> - Invalid credentials (3-4 cases)
> - Validation (5-6 cases for empty, format, length)
> - Security (2-3 cases for injection, brute force)
> - UI/UX (3-4 cases for error messages, password mask)
> - Edge cases (2-3 cases for special characters, session)"

---

*Template Version: 1.0 | Ready for Portfolio*