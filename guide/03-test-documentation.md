# 3️⃣ Test Documentation

Documentation is how you prove your work, communicate with the team, and ensure coverage. Master this to look professional.

---

## Test Plan

### What is a Test Plan?

**Definition**: A document that describes the scope, approach, resources, and schedule of testing activities.

**Analogy**: Like a project plan for testing. It answers: What will we test? How? When? With what resources? What are the risks?

### Why Test Plan Matters

1. **Alignment**: Everyone agrees on testing scope and approach
2. **Resource Planning**: Know what people, tools, and environments needed
3. **Risk Management**: Identify and plan for potential problems
4. **Measurement**: Define what "done" and "success" mean
5. **Communication**: Stakeholders know what to expect

### Test Plan Components (IEEE 829 Standard)

#### 1. Test Plan Identifier
- Unique ID and version
- Example: TP-ECOM-2024-001-v1.0

#### 2. Introduction
- Purpose of the document
- Project overview

#### 3. Test Items
- What's being tested
- Features, modules, versions

#### 4. Features to be Tested
- Specific functionality in scope
```
In Scope:
- User registration and login
- Product search and filtering
- Shopping cart operations
- Checkout and payment
- Order history
```

#### 5. Features NOT to be Tested
- What's excluded and why
```
Out of Scope:
- Admin panel (separate test plan)
- Legacy payment gateway (deprecated)
- Mobile app (separate test plan)
```

#### 6. Approach/Strategy
- Types of testing to perform
- Techniques to use
```
Approach:
- Functional testing using BVA and EP
- Regression testing of critical paths
- Smoke testing for each build
- Exploratory testing for new features
- Cross-browser testing (Chrome, Firefox, Safari)
```

#### 7. Pass/Fail Criteria (Entry/Exit Criteria)

**Entry Criteria** (when to start testing):
- Build deployed to test environment
- Build passes smoke test
- Test data is prepared
- All P0/P1 bugs from previous cycle fixed

**Exit Criteria** (when testing is complete):
- 100% of test cases executed
- 95% pass rate achieved
- Zero P0/P1 bugs open
- All P2 bugs triaged
- Sign-off from stakeholders

#### 8. Test Deliverables
- Test plan document
- Test cases
- Test execution reports
- Bug reports
- RTM (Requirements Traceability Matrix)

#### 9. Testing Environment
```
Environment:
- Server: AWS EC2 t3.medium
- URL: https://staging.example.com
- Database: PostgreSQL 14
- Browsers: Chrome 120+, Firefox 121+, Safari 17+
- Devices: Desktop, iPhone 14, Samsung Galaxy S23
```

#### 10. Test Schedule
| Phase | Start | End | Owner |
|-------|-------|-----|-------|
| Test Planning | Jan 5 | Jan 8 | QA Lead |
| Test Design | Jan 9 | Jan 15 | QA Team |
| Environment Setup | Jan 12 | Jan 14 | DevOps |
| Test Execution | Jan 16 | Jan 25 | QA Team |
| Bug Fixes | Jan 16 | Jan 28 | Dev Team |
| Regression | Jan 26 | Jan 28 | QA Team |
| Sign-off | Jan 29 | Jan 30 | All |

#### 11. Responsibilities
| Role | Responsibilities |
|------|------------------|
| QA Lead | Test planning, resource allocation, reporting |
| QA Engineers | Test design, execution, bug reporting |
| Developers | Bug fixes, unit testing |
| DevOps | Environment setup, deployments |
| Product Owner | Requirement clarification, sign-off |

#### 12. Risks and Mitigations
| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Environment unstable | High | Medium | Backup env ready |
| Resource unavailable | Medium | Low | Cross-train team |
| Requirements change | High | Medium | Change control process |
| Third-party API down | High | Low | Mock services |

### Interview Q&A: Test Plan

**Q: What is a test plan?**
> A: A test plan is a document that defines the scope, approach, resources, and schedule for testing. It includes what we'll test, how we'll test, entry/exit criteria, environments, risks, and responsibilities. It ensures everyone is aligned and provides a roadmap for QA activities.

**Q: Who creates the test plan?**
> A: Typically the QA Lead or Test Manager creates the test plan with input from the QA team, developers, and product owner. As a fresher, I would contribute by identifying test scenarios and reviewing the plan.

**Q: What are entry and exit criteria?**
> A: Entry criteria define conditions that must be met before testing starts—like having a stable build, test environment ready, and test data prepared. Exit criteria define when testing is complete—like 100% execution, acceptable defect counts, and stakeholder sign-off.

---

## Test Scenarios

### What are Test Scenarios?

**Definition**: High-level descriptions of WHAT to test, without detailed steps. They capture user actions and goals.

**Analogy**: If test cases are recipes with detailed steps, test scenarios are menu items—they tell you what dishes exist without how to cook them.

### Test Scenario vs Test Case

| Aspect | Test Scenario | Test Case |
|--------|---------------|-----------|
| Detail Level | High-level | Detailed |
| Contains | What to test | How to test |
| Example | "Verify user can login" | Step 1: Go to login page. Step 2: Enter email... |
| Audience | All stakeholders | Testers |
| Number | Fewer | Many (per scenario) |

### How to Write Test Scenarios

**Format**: "Verify that [user action/feature] [expected outcome]"

**Tips**:
- Keep it simple and readable
- One scenario = one test objective
- Don't include steps—that's for test cases
- Cover positive, negative, and edge cases

### Real-Life Example: E-commerce Login

**Test Scenarios**:

| ID | Test Scenario |
|----|---------------|
| TS01 | Verify user can login with valid email and password |
| TS02 | Verify appropriate error appears for invalid password |
| TS03 | Verify appropriate error appears for invalid email format |
| TS04 | Verify user cannot login with empty email field |
| TS05 | Verify user cannot login with empty password field |
| TS06 | Verify "Forgot Password" link redirects correctly |
| TS07 | Verify "Remember Me" checkbox persists login across sessions |
| TS08 | Verify account lockout after 5 failed attempts |
| TS09 | Verify user can login using Google OAuth |
| TS10 | Verify session timeout after inactivity |
| TS11 | Verify password field masks input characters |
| TS12 | Verify login works across different browsers |

From these 12 scenarios, we might derive 40+ detailed test cases.

---

## Test Cases

### What is a Test Case?

**Definition**: A detailed document specifying inputs, execution steps, and expected results to verify a specific requirement.

### Test Case Components

| Component | Description | Example |
|-----------|-------------|---------|
| Test Case ID | Unique identifier | TC-LOGIN-001 |
| Test Scenario ID | Parent scenario | TS01 |
| Title | Brief description | Verify successful login with valid credentials |
| Preconditions | Required setup | User account exists; user is logged out |
| Test Data | Inputs needed | Email: test@example.com, Pass: Valid@123 |
| Steps | Detailed actions | 1. Navigate to login page... |
| Expected Result | What should happen | User redirected to dashboard |
| Actual Result | What actually happened | (filled during execution) |
| Status | Pass/Fail/Blocked | (filled during execution) |
| Priority | P0/P1/P2 | P0 |
| Requirement ID | Traceability | REQ-AUTH-001 |

### Sample Test Cases: Login Feature

#### Test Case 1: Successful Login

```
TEST CASE ID: TC-LOGIN-001
TITLE: Verify successful login with valid credentials
PRIORITY: P0
REQUIREMENT: REQ-AUTH-001

PRECONDITIONS:
- User account exists with email: test@example.com
- User is logged out
- Browser cache cleared

TEST DATA:
- Email: test@example.com
- Password: Valid@123

STEPS:
1. Navigate to https://example.com/login
2. Enter "test@example.com" in email field
3. Enter "Valid@123" in password field
4. Click "Login" button

EXPECTED RESULT:
- User is redirected to dashboard (/dashboard)
- Welcome message displays username
- Session cookie is set
- Login event logged in audit trail

ACTUAL RESULT: [To be filled]
STATUS: [Pass/Fail/Blocked]
EXECUTED BY: [Tester name]
EXECUTION DATE: [Date]
DEFECT ID: [If failed]
```

#### Test Case 2: Invalid Password

```
TEST CASE ID: TC-LOGIN-002
TITLE: Verify error message for invalid password
PRIORITY: P0
REQUIREMENT: REQ-AUTH-002

PRECONDITIONS:
- User account exists with email: test@example.com
- User is logged out

TEST DATA:
- Email: test@example.com
- Password: WrongPassword123

STEPS:
1. Navigate to https://example.com/login
2. Enter "test@example.com" in email field
3. Enter "WrongPassword123" in password field
4. Click "Login" button

EXPECTED RESULT:
- User stays on login page
- Error message displays: "Invalid email or password"
- Password field is cleared
- Email field retains value
- Failed attempt is logged

ACTUAL RESULT: [To be filled]
STATUS: [Pass/Fail/Blocked]
```

#### Test Case 3: Boundary Value Test

```
TEST CASE ID: TC-LOGIN-003
TITLE: Verify login with minimum length password (8 characters)
PRIORITY: P1
REQUIREMENT: REQ-AUTH-003

PRECONDITIONS:
- User account exists with 8-character password
- Password: Abc@1234

TEST DATA:
- Email: minpass@example.com
- Password: Abc@1234 (exactly 8 characters)

STEPS:
1. Navigate to login page
2. Enter "minpass@example.com" in email field
3. Enter "Abc@1234" in password field
4. Click "Login" button

EXPECTED RESULT:
- Login successful
- User redirected to dashboard

ACTUAL RESULT: [To be filled]
STATUS: [Pass/Fail/Blocked]
```

#### Test Case 4: Negative Test

```
TEST CASE ID: TC-LOGIN-004
TITLE: Verify SQL injection is prevented in email field
PRIORITY: P0
REQUIREMENT: REQ-SEC-001

PRECONDITIONS:
- User is on login page

TEST DATA:
- Email: ' OR '1'='1
- Password: anything

STEPS:
1. Navigate to login page
2. Enter "' OR '1'='1" in email field
3. Enter "anything" in password field
4. Click "Login" button

EXPECTED RESULT:
- Login fails
- Error message: "Invalid email format" (input sanitized)
- No database error exposed
- Attempt logged as potential attack

ACTUAL RESULT: [To be filled]
STATUS: [Pass/Fail/Blocked]
```

### Best Practices for Test Cases

1. **One test case = One verification**
2. **Independent**: Don't rely on other test cases
3. **Clear steps**: Anyone should be able to execute
4. **Specific expected results**: Not vague
5. **Traceable**: Link to requirements
6. **Maintainable**: Update when requirements change

### Interview Q&A: Test Cases

**Q: What makes a good test case?**
> A: A good test case is:
> - **Clear**: Unambiguous steps anyone can follow
> - **Atomic**: Tests one thing only
> - **Independent**: Doesn't depend on other test cases
> - **Traceable**: Links to a requirement
> - **Repeatable**: Same steps yield same results
> - **Has specific expected results**: Not vague outcomes

**Q: How many test cases should you write?**
> A: Enough to achieve adequate coverage based on risk. I use techniques like BVA, EP, and decision tables to derive sufficient cases without redundancy. For critical features, I write more; for low-risk features, fewer. Quality matters more than quantity.

---

## Test Reports

### What is a Test Report?

**Definition**: A document summarizing test execution results, defects found, coverage achieved, and quality assessment.

### Types of Test Reports

1. **Daily Status Report**: Daily progress update
2. **Test Summary Report**: End of testing phase summary
3. **Defect Report**: Bug statistics and trends
4. **Release Sign-off Report**: Final quality assessment

### Test Report Components

#### Test Execution Summary

```
TEST EXECUTION SUMMARY
Project: E-commerce Web App
Release: v2.4.0
Report Date: January 25, 2024
Prepared By: [QA Lead Name]

OVERALL STATUS: PASS (with observations)

┌─────────────────────────────────────────────────┐
│              EXECUTION SUMMARY                  │
├─────────────────────────────────────────────────┤
│ Total Test Cases:     150                       │
│ Executed:             150 (100%)                │
│ Passed:               142 (94.7%)               │
│ Failed:                 5 (3.3%)                │
│ Blocked:                3 (2.0%)                │
└─────────────────────────────────────────────────┘

DEFECT SUMMARY:
┌───────────────────────────────────────────────────┐
│ Severity    │ Open │ Fixed │ Closed │ Total      │
├─────────────┼──────┼───────┼────────┼────────────│
│ Critical    │  0   │   1   │    1   │     2      │
│ Major       │  2   │   3   │    3   │     8      │
│ Minor       │  3   │   2   │    5   │    10      │
│ Trivial     │  1   │   0   │    2   │     3      │
├─────────────┼──────┼───────┼────────┼────────────│
│ TOTAL       │  6   │   6   │   11   │    23      │
└─────────────────────────────────────────────────┘

EXIT CRITERIA STATUS:
✓ 100% test cases executed
✓ 95%+ pass rate achieved (94.7% - within tolerance)
✓ Zero critical bugs open
✗ 2 major bugs open (see risk section)
✓ Regression suite passed
✓ Cross-browser testing completed
```

#### Module-wise Results

```
MODULE-WISE RESULTS:
┌────────────────┬───────┬────────┬────────┬─────────┐
│ Module         │ Total │ Passed │ Failed │ Blocked │
├────────────────┼───────┼────────┼────────┼─────────┤
│ Authentication │   25  │   24   │    1   │    0    │
│ Product Search │   20  │   20   │    0   │    0    │
│ Shopping Cart  │   30  │   28   │    1   │    1    │
│ Checkout       │   35  │   32   │    2   │    1    │
│ Order History  │   20  │   19   │    1   │    0    │
│ User Profile   │   20  │   19   │    0   │    1    │
├────────────────┼───────┼────────┼────────┼─────────┤
│ TOTAL          │  150  │  142   │    5   │    3    │
└────────────────┴───────┴────────┴────────┴─────────┘
```

#### Risk Assessment

```
RISKS AND RECOMMENDATIONS:

HIGH RISK:
- BUG-2024-015: Checkout fails intermittently on slow networks
  Impact: May affect ~5% of users
  Recommendation: Fix before release or implement retry mechanism

MEDIUM RISK:
- BUG-2024-018: Cart total rounds incorrectly for 3+ decimal prices
  Impact: Rare scenario but financial accuracy concern
  Recommendation: Fix in next patch release

OBSERVATIONS:
- Performance degraded 15% compared to v2.3.0 (needs investigation)
- Mobile Safari shows minor UI alignment issues

RECOMMENDATION:
Proceed with release with monitoring. Schedule patch for open major bugs.
```

### Interview Q&A: Test Reports

**Q: What information should a test report contain?**
> A: A test report should include:
> - Execution summary (total, passed, failed, blocked)
> - Defect summary by severity and status
> - Module-wise results
> - Exit criteria status
> - Risks and recommendations
> - Overall release readiness assessment
> 
> It should help stakeholders make informed release decisions.

---

## Requirements Traceability Matrix (RTM)

### What is RTM?

**Definition**: A document that maps requirements to test cases to ensure complete coverage and track testing status.

**Purpose**: 
- Prove all requirements are tested
- Identify gaps in coverage
- Track testing progress
- Support impact analysis when requirements change

### RTM Structure

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                        REQUIREMENTS TRACEABILITY MATRIX                              │
├───────┬─────────────────────────┬──────────────┬────────┬───────────┬────────────────┤
│ Req   │ Requirement             │ Test Cases   │ Status │ Defects   │ Comments       │
│ ID    │ Description             │              │        │           │                │
├───────┼─────────────────────────┼──────────────┼────────┼───────────┼────────────────┤
│REQ-001│ User can register       │ TC-001,002,  │ PASS   │ None      │                │
│       │ with email and password │ 003,004,005  │        │           │                │
├───────┼─────────────────────────┼──────────────┼────────┼───────────┼────────────────┤
│REQ-002│ User can login with     │ TC-010,011,  │ PASS   │ BUG-001   │ Minor UI issue │
│       │ valid credentials       │ 012,013      │        │ (Fixed)   │                │
├───────┼─────────────────────────┼──────────────┼────────┼───────────┼────────────────┤
│REQ-003│ Password must be        │ TC-020,021,  │ PASS   │ None      │                │
│       │ 8-20 characters         │ 022          │        │           │                │
├───────┼─────────────────────────┼──────────────┼────────┼───────────┼────────────────┤
│REQ-004│ Account locks after     │ TC-030,031   │ FAIL   │ BUG-010   │ Open - P1      │
│       │ 5 failed attempts       │              │        │           │                │
├───────┼─────────────────────────┼──────────────┼────────┼───────────┼────────────────┤
│REQ-005│ User can add items      │ TC-040,041,  │ PASS   │ None      │                │
│       │ to shopping cart        │ 042,043,044  │        │           │                │
├───────┼─────────────────────────┼──────────────┼────────┼───────────┼────────────────┤
│REQ-006│ User can checkout       │ TC-050,051,  │ PASS   │ BUG-015   │ BUG-015 fixed, │
│       │ with credit card        │ 052,053,054  │        │ (Fixed)   │ retested       │
└───────┴─────────────────────────┴──────────────┴────────┴───────────┴────────────────┘

COVERAGE SUMMARY:
- Total Requirements: 25
- Requirements Covered: 25 (100%)
- Requirements Passed: 23 (92%)
- Requirements Failed: 2 (8%)
```

### Forward vs Backward Traceability

**Forward Traceability**:
- Requirements → Test Cases
- Ensures every requirement has test coverage

**Backward Traceability**:
- Test Cases → Requirements
- Ensures every test case maps to a valid requirement (no orphan tests)

**Bi-directional Traceability**:
- Both directions
- Complete coverage and validity check

### How to Use RTM

1. **During Test Design**: Ensure each requirement has test cases
2. **During Execution**: Update status as tests run
3. **When Requirements Change**: Identify affected test cases
4. **For Reporting**: Show coverage to stakeholders
5. **For Audits**: Prove testing completeness

### Interview Q&A: RTM

**Q: What is RTM and why is it important?**
> A: RTM (Requirements Traceability Matrix) maps requirements to test cases. It's important because it:
> - Proves complete coverage (every requirement tested)
> - Identifies gaps (requirements without tests)
> - Supports impact analysis (if requirement changes, which tests need updating)
> - Provides visibility to stakeholders on testing progress
> - Helps in audits and compliance

**Q: How do you handle a new requirement added mid-project?**
> A: I would:
> 1. Add the requirement to RTM with new ID
> 2. Analyze impact on existing features
> 3. Design new test cases covering the requirement
> 4. Link test cases to requirement in RTM
> 5. Add to test execution queue with appropriate priority
> 6. Update test plan if scope significantly changed

---

## Complete Templates

### Test Plan Template

```markdown
# TEST PLAN

**Document ID**: TP-[PROJECT]-[YEAR]-[VERSION]
**Project**: [Project Name]
**Version**: [Document Version]
**Created By**: [Author]
**Created Date**: [Date]
**Approved By**: [Approver]

---

## 1. INTRODUCTION

### 1.1 Purpose
[Describe the purpose of this test plan]

### 1.2 Scope
[What this plan covers]

### 1.3 References
[Related documents]

---

## 2. TEST ITEMS

| Item | Version | Description |
|------|---------|-------------|
| [Module 1] | [Version] | [Description] |
| [Module 2] | [Version] | [Description] |

---

## 3. FEATURES TO BE TESTED

- [ ] Feature 1
- [ ] Feature 2
- [ ] Feature 3

---

## 4. FEATURES NOT TO BE TESTED

| Feature | Reason |
|---------|--------|
| [Feature] | [Reason for exclusion] |

---

## 5. APPROACH

### 5.1 Test Types
- Functional Testing
- Regression Testing
- [Other types]

### 5.2 Test Techniques
- Boundary Value Analysis
- Equivalence Partitioning
- [Other techniques]

---

## 6. ENTRY/EXIT CRITERIA

### Entry Criteria
- [ ] Build deployed to test environment
- [ ] Smoke test passed
- [ ] Test data prepared

### Exit Criteria
- [ ] 100% test cases executed
- [ ] 95%+ pass rate
- [ ] Zero P0/P1 bugs open

---

## 7. TEST ENVIRONMENT

| Component | Details |
|-----------|---------|
| Server | [Details] |
| Database | [Details] |
| Browsers | [Details] |

---

## 8. TEST SCHEDULE

| Phase | Start | End | Owner |
|-------|-------|-----|-------|
| [Phase] | [Date] | [Date] | [Owner] |

---

## 9. RESPONSIBILITIES

| Role | Name | Responsibilities |
|------|------|------------------|
| [Role] | [Name] | [Responsibilities] |

---

## 10. RISKS AND MITIGATIONS

| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [Impact] | [Mitigation] |

---

## 11. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| [Role] | [Name] | | |
```

### Test Case Template

```markdown
# TEST CASE

**Test Case ID**: TC-[MODULE]-[NUMBER]
**Test Scenario**: [Parent scenario ID]
**Title**: [Descriptive title]
**Priority**: [P0/P1/P2]
**Type**: [Positive/Negative/Boundary]
**Requirement**: [Requirement ID]

---

**Preconditions**:
- [Condition 1]
- [Condition 2]

**Test Data**:
- [Data 1]: [Value]
- [Data 2]: [Value]

---

**Steps**:
| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | [Action] | [Expected] |
| 2 | [Action] | [Expected] |
| 3 | [Action] | [Expected] |

---

**Expected Result**:
[Final expected outcome]

**Actual Result**:
[To be filled during execution]

**Status**: [ ] Pass  [ ] Fail  [ ] Blocked

**Defect ID**: [If failed]

---

**Execution Details**:
- Executed By: [Name]
- Execution Date: [Date]
- Environment: [Environment]
- Notes: [Any notes]
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────┐
│                 TEST DOCUMENTATION                       │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  TEST PLAN: Strategy document                            │
│  • What to test, how, when, who                          │
│  • Entry/Exit criteria                                   │
│  • Risks and mitigations                                 │
│                                                          │
│  TEST SCENARIO: High-level (WHAT to test)                │
│  • "Verify user can login with valid credentials"        │
│                                                          │
│  TEST CASE: Detailed (HOW to test)                       │
│  • Steps, data, expected result                          │
│  • One case = One verification                           │
│                                                          │
│  TEST REPORT: Results and recommendations                │
│  • Pass/Fail counts                                      │
│  • Defect summary                                        │
│  • Release readiness                                     │
│                                                          │
│  RTM: Requirements ↔ Test Cases mapping                  │
│  • Forward: Req → Tests (coverage)                       │
│  • Backward: Tests → Req (validity)                      │
│  • Use for impact analysis                               │
│                                                          │
└─────────────────────────────────────────────────────────┘
```
