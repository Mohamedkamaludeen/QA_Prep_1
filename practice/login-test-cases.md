# 🔐 Login Page Test Cases - Practice Exercise

> Complete set of test cases for a typical login functionality

---

## Module Information

| Field | Value |
|-------|-------|
| **Application** | E-commerce Web Application |
| **Module** | User Authentication |
| **Feature** | Login |
| **Page URL** | https://app.example.com/login |
| **Created By** | [Your Name] |
| **Total Test Cases** | 25 |

---

## Test Environment

| Component | Details |
|-----------|---------|
| Browsers | Chrome 120+, Firefox 115+, Safari 17+, Edge 120+ |
| Devices | Desktop, Tablet, Mobile |
| OS | Windows 11, macOS, iOS, Android |

---

## Login Page Elements

```
┌─────────────────────────────────────────────────────┐
│                     LOGIN                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Email Address                                      │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  Password                                           │
│  ┌─────────────────────────────────────────────┐   │
│  │                                         👁️  │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ☐ Remember Me              Forgot Password?        │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │              LOGIN                          │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ─────────────── OR ───────────────                │
│                                                     │
│  [G] Continue with Google                          │
│  [f] Continue with Facebook                        │
│                                                     │
│  Don't have an account? Sign Up                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## Positive Test Cases

### TC_LOGIN_001: Valid Login with Correct Credentials

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_001 |
| **Title** | Verify successful login with valid email and password |
| **Priority** | High |
| **Type** | Positive |

**Preconditions:**
- User account exists: testuser@email.com / Password123!
- User is not logged in
- User is on login page

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter email: testuser@email.com | Email displayed in field |
| 2 | Enter password: Password123! | Password masked as dots |
| 3 | Click "Login" button | Loading indicator appears |
| 4 | Wait for response | Redirected to dashboard |

**Expected Result:**
- User successfully logged in
- Redirected to /dashboard
- User name displayed in header
- Session cookie created

**Test Data:** testuser@email.com / Password123!

---

### TC_LOGIN_002: Login with "Remember Me" Checked

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_002 |
| **Title** | Verify "Remember Me" persists session after browser close |
| **Priority** | Medium |
| **Type** | Positive |

**Preconditions:**
- Valid user account exists
- User is on login page

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter valid email | Email displayed |
| 2 | Enter valid password | Password masked |
| 3 | Check "Remember Me" checkbox | Checkbox is selected |
| 4 | Click "Login" | Successful login |
| 5 | Close browser completely | Browser closes |
| 6 | Reopen browser and navigate to app | App loads |
| 7 | Observe login state | User still logged in |

**Expected Result:**
- User remains logged in after browser restart
- Session persists for 30 days (or configured duration)

---

### TC_LOGIN_003: Login with Email Having Different Cases

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_003 |
| **Title** | Verify login accepts email regardless of case |
| **Priority** | Medium |
| **Type** | Positive |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter email: TESTUSER@EMAIL.COM | Email accepted |
| 2 | Enter correct password | Password accepted |
| 3 | Click "Login" | Successful login |

**Test Data:**
- Original: testuser@email.com
- Test with: TESTUSER@EMAIL.COM, TestUser@Email.Com

**Expected Result:**
- Email comparison is case-insensitive
- Login succeeds with any case variation

---

## Negative Test Cases

### TC_LOGIN_004: Login with Incorrect Password

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_004 |
| **Title** | Verify error message for incorrect password |
| **Priority** | High |
| **Type** | Negative |

**Preconditions:**
- User account exists: testuser@email.com

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter email: testuser@email.com | Email displayed |
| 2 | Enter wrong password: WrongPass123 | Password masked |
| 3 | Click "Login" | Form submitted |
| 4 | Observe response | Error displayed |

**Expected Result:**
- Login fails
- Error: "Invalid email or password" (generic for security)
- User remains on login page
- Password field cleared
- No session created

**Note:** Error should NOT specify "incorrect password" (security risk)

---

### TC_LOGIN_005: Login with Non-existent Email

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_005 |
| **Title** | Verify error for unregistered email address |
| **Priority** | High |
| **Type** | Negative |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter email: nonexistent@email.com | Email displayed |
| 2 | Enter any password | Password masked |
| 3 | Click "Login" | Form submitted |

**Expected Result:**
- Login fails
- Error: "Invalid email or password" (same generic message)
- No information leakage about account existence

---

### TC_LOGIN_006: Login with Empty Email Field

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_006 |
| **Title** | Verify validation when email field is empty |
| **Priority** | High |
| **Type** | Negative / Boundary |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Leave email field empty | Field is blank |
| 2 | Enter password: Password123! | Password displayed |
| 3 | Click "Login" | Validation triggers |

**Expected Result:**
- Form not submitted (client-side validation)
- Error: "Email is required" OR
- HTML5 validation: "Please fill out this field"
- Focus moves to email field

---

### TC_LOGIN_007: Login with Empty Password Field

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_007 |
| **Title** | Verify validation when password field is empty |
| **Priority** | High |
| **Type** | Negative / Boundary |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter email: testuser@email.com | Email displayed |
| 2 | Leave password empty | Field is blank |
| 3 | Click "Login" | Validation triggers |

**Expected Result:**
- Form not submitted
- Error: "Password is required"
- Focus moves to password field

---

### TC_LOGIN_008: Login with Both Fields Empty

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_008 |
| **Title** | Verify validation when both fields are empty |
| **Priority** | Medium |
| **Type** | Negative |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Leave email empty | Blank |
| 2 | Leave password empty | Blank |
| 3 | Click "Login" | Validation triggers |

**Expected Result:**
- Form not submitted
- Validation errors for both fields
- First error focused

---

### TC_LOGIN_009: Login with Invalid Email Format

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_009 |
| **Title** | Verify validation for invalid email formats |
| **Priority** | High |
| **Type** | Negative |

**Test Data (Invalid Formats):**

| Invalid Email | Reason |
|---------------|--------|
| testuser | No @ symbol |
| testuser@ | No domain |
| @email.com | No local part |
| test@.com | No domain name |
| test@email | No TLD |
| test user@email.com | Contains space |
| test@@email.com | Double @ |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter invalid email (from list) | Email displayed |
| 2 | Enter any password | Password displayed |
| 3 | Click "Login" | Validation triggers |

**Expected Result:**
- Validation error: "Please enter a valid email address"
- Form not submitted

---

## Security Test Cases

### TC_LOGIN_010: SQL Injection Prevention

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_010 |
| **Title** | Verify system prevents SQL injection attacks |
| **Priority** | Critical |
| **Type** | Security |

**Test Data (SQL Injection Payloads):**

| Field | Payload |
|-------|---------|
| Email | `' OR '1'='1` |
| Email | `admin'--` |
| Email | `'; DROP TABLE users;--` |
| Password | `' OR '1'='1` |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter SQL injection payload in email | Input accepted |
| 2 | Enter any password | Input accepted |
| 3 | Click "Login" | Form submitted |

**Expected Result:**
- Login fails with standard error message
- NO unauthorized access
- No SQL errors exposed
- Input properly sanitized/escaped

---

### TC_LOGIN_011: XSS Prevention

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_011 |
| **Title** | Verify system prevents XSS attacks |
| **Priority** | Critical |
| **Type** | Security |

**Test Data:**

| Payload |
|---------|
| `<script>alert('XSS')</script>` |
| `<img src=x onerror=alert('XSS')>` |
| `javascript:alert('XSS')` |

**Expected Result:**
- No script execution
- Input is escaped/sanitized
- No alert boxes appear

---

### TC_LOGIN_012: Account Lockout After Failed Attempts

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_012 |
| **Title** | Verify account lockout after 5 failed login attempts |
| **Priority** | High |
| **Type** | Security |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter valid email | Email displayed |
| 2 | Enter wrong password | Password masked |
| 3 | Click "Login" | "Invalid credentials" (Attempt 1) |
| 4 | Repeat steps 2-3 four more times | Attempts 2-5 |
| 5 | Try 6th attempt | Account locked message |

**Expected Result:**
- After 5 failed attempts, account is locked
- Message: "Account locked. Please try again in 30 minutes or reset password."
- Even correct password won't work during lockout
- Lockout logged for security audit

---

### TC_LOGIN_013: Password Not Visible in Page Source

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_013 |
| **Title** | Verify password is not exposed in page source or network |
| **Priority** | Critical |
| **Type** | Security |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter password in login form | Password masked |
| 2 | Right-click → View Page Source | Inspect HTML |
| 3 | Check password field | type="password" |
| 4 | Open DevTools → Network tab | Monitor requests |
| 5 | Submit login form | Request sent |
| 6 | Check request payload | Password handling |

**Expected Result:**
- Password field has type="password"
- Password not visible in autocomplete suggestions
- Request sent over HTTPS
- Password not in URL (POST request)

---

## UI/UX Test Cases

### TC_LOGIN_014: Password Show/Hide Toggle

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_014 |
| **Title** | Verify password visibility toggle functionality |
| **Priority** | Medium |
| **Type** | UI/Functional |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter password: Password123! | Password shown as dots (••••••••••) |
| 2 | Click eye icon (👁️) | Password visible: Password123! |
| 3 | Click eye icon again | Password hidden again |

**Expected Result:**
- Toggle works correctly
- Password value doesn't change
- Icon changes to indicate state

---

### TC_LOGIN_015: Tab Navigation Order

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_015 |
| **Title** | Verify correct tab order through form elements |
| **Priority** | Low |
| **Type** | Accessibility/UI |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Click in email field | Email focused |
| 2 | Press Tab | Password field focused |
| 3 | Press Tab | "Remember Me" focused |
| 4 | Press Tab | "Forgot Password" focused |
| 5 | Press Tab | "Login" button focused |

**Expected Result:**
- Logical tab order: Email → Password → Remember Me → Forgot Password → Login
- Visual focus indicator visible

---

### TC_LOGIN_016: Enter Key Submits Form

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_016 |
| **Title** | Verify form submits when pressing Enter key |
| **Priority** | Medium |
| **Type** | UI |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter valid email | Email displayed |
| 2 | Enter valid password | Password displayed |
| 3 | Press Enter key | Form submits |

**Expected Result:**
- Form submits on Enter key (without clicking button)
- Same behavior as clicking Login button

---

### TC_LOGIN_017: Error Message Clears on New Input

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_017 |
| **Title** | Verify error messages clear when user starts typing |
| **Priority** | Low |
| **Type** | UI/UX |

**Test Steps:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Submit form with invalid data | Error message displayed |
| 2 | Start typing in email field | Error clears |

**Expected Result:**
- Error message disappears when user corrects input
- Better user experience

---

## Boundary Test Cases

### TC_LOGIN_018: Email at Maximum Length

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_018 |
| **Title** | Verify login with email at maximum allowed length |
| **Priority** | Medium |
| **Type** | Boundary |

**Test Data:**
- Max email length: 254 characters (RFC 5321)
- Test email: 64 chars local + @ + 189 chars domain = 254 chars

**Expected Result:**
- If account exists, login succeeds
- No truncation or errors

---

### TC_LOGIN_019: Password at Minimum Length

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_019 |
| **Title** | Verify login with password at minimum length (8 chars) |
| **Priority** | Medium |
| **Type** | Boundary |

**Test Data:** Password exactly 8 characters: `Pass123!`

**Expected Result:**
- Login succeeds with 8-character password
- Boundary accepted

---

### TC_LOGIN_020: Password Below Minimum Length

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_020 |
| **Title** | Verify validation for password below minimum |
| **Priority** | Medium |
| **Type** | Boundary |

**Test Data:** Password with 7 characters: `Pass12!`

**Expected Result:**
- Validation error: "Password must be at least 8 characters"
- Form not submitted

---

## Cross-Browser Test Cases

### TC_LOGIN_021: Login on Chrome

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_021 |
| **Title** | Verify login functionality on Chrome browser |
| **Priority** | High |
| **Type** | Compatibility |

**Environment:** Chrome 120+, Windows 11

**Test:** Execute TC_LOGIN_001 (valid login)

**Expected Result:** All functionality works as expected

---

### TC_LOGIN_022: Login on Firefox

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_022 |
| **Title** | Verify login functionality on Firefox browser |
| **Priority** | High |
| **Type** | Compatibility |

**Environment:** Firefox 115+, Windows 11

---

### TC_LOGIN_023: Login on Safari

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_023 |
| **Title** | Verify login functionality on Safari browser |
| **Priority** | High |
| **Type** | Compatibility |

**Environment:** Safari 17+, macOS Sonoma

---

### TC_LOGIN_024: Login on Mobile (iOS)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_024 |
| **Title** | Verify login on iOS mobile device |
| **Priority** | High |
| **Type** | Compatibility |

**Environment:** iPhone 14, Safari, iOS 17

**Additional Checks:**
- Virtual keyboard appears
- Form fits mobile viewport
- Touch targets large enough (44x44px)

---

### TC_LOGIN_025: Login on Mobile (Android)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_LOGIN_025 |
| **Title** | Verify login on Android mobile device |
| **Priority** | High |
| **Type** | Compatibility |

**Environment:** Samsung Galaxy S23, Chrome, Android 14

---

## Test Case Summary

| Category | Count | IDs |
|----------|-------|-----|
| Positive | 3 | TC_001-003 |
| Negative | 6 | TC_004-009 |
| Security | 4 | TC_010-013 |
| UI/UX | 4 | TC_014-017 |
| Boundary | 3 | TC_018-020 |
| Cross-Browser | 5 | TC_021-025 |
| **TOTAL** | **25** | |

---

## Additional Scenarios to Consider

| Scenario | Priority |
|----------|----------|
| Login with social accounts (Google, Facebook) | High |
| Session timeout behavior | Medium |
| Concurrent login from multiple devices | Medium |
| Login during password reset flow | Medium |
| CAPTCHA after failed attempts | Medium |
| Two-factor authentication | High |
| Login with different locales/languages | Low |

---

## Practice Exercise

### Your Task:
1. Pick 5 test cases and execute them on https://www.saucedemo.com/
2. Document actual results
3. Report any bugs found using the bug report template

### Test Credentials for saucedemo.com:
- standard_user / secret_sauce
- locked_out_user / secret_sauce
- problem_user / secret_sauce
- performance_glitch_user / secret_sauce

---

*Practice File Version: 1.0 | Ready for Portfolio*