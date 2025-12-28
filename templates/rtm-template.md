# 📋 Requirements Traceability Matrix (RTM) Template

> Track every requirement through design, test cases, and defects

---

## What is RTM?

**Requirements Traceability Matrix** is a document that maps and traces requirements with test cases. It ensures every requirement is tested and nothing is missed.

### Why RTM is Important

| Benefit | Explanation |
|---------|-------------|
| **Coverage** | Ensures 100% requirement coverage |
| **Traceability** | Links requirements → test cases → defects |
| **Impact Analysis** | Shows which tests affected by requirement change |
| **Audit Trail** | Proves all requirements were tested |
| **Gap Identification** | Reveals untested requirements |

---

## RTM Template

### Simple RTM Format

| Req ID | Requirement Description | Test Scenario ID | Test Case ID | Test Status | Defect ID |
|--------|------------------------|------------------|--------------|-------------|-----------|
| REQ_001 | [Requirement text] | TS_001 | TC_001, TC_002 | Pass/Fail | BUG_XXX |
| REQ_002 | [Requirement text] | TS_002 | TC_003, TC_004 | Pass | - |

---

### Detailed RTM Format

| # | Req ID | Requirement | Priority | Test Scenario | Test Cases | Execution Status | Defects | Coverage |
|---|--------|-------------|----------|---------------|------------|------------------|---------|----------|
| 1 | REQ_001 | | High/Med/Low | TS_XXX | TC_XXX | Pass/Fail/Pending | BUG_XXX | ✅/❌ |

---

## Complete RTM Example: E-commerce Login Module

### Project: E-commerce Application
### Module: User Authentication
### Version: 1.0
### Prepared By: [Your Name]
### Date: [DD/MM/YYYY]

---

### RTM Matrix

| # | Req ID | Requirement Description | Priority | Business Rule | Test Scenario ID | Test Case IDs | # of TC | Execution Status | Pass | Fail | Defect IDs | Comments |
|---|--------|------------------------|----------|---------------|------------------|---------------|---------|------------------|------|------|------------|----------|
| 1 | REQ_AUTH_001 | User shall be able to login with valid email and password | High | Email format: xxx@xxx.xxx, Password: min 8 chars | TS_LOGIN_001 | TC_LOGIN_001, TC_LOGIN_002, TC_LOGIN_003 | 3 | Complete | 3 | 0 | - | All passed |
| 2 | REQ_AUTH_002 | System shall display error for invalid credentials | High | Max 5 attempts before lockout | TS_LOGIN_002 | TC_LOGIN_004, TC_LOGIN_005, TC_LOGIN_006, TC_LOGIN_007 | 4 | Complete | 3 | 1 | BUG-101 | Error message not specific |
| 3 | REQ_AUTH_003 | User shall be able to reset password via email | High | Reset link valid for 24 hours | TS_LOGIN_003 | TC_LOGIN_008, TC_LOGIN_009, TC_LOGIN_010 | 3 | Complete | 3 | 0 | - | - |
| 4 | REQ_AUTH_004 | System shall lock account after 5 failed attempts | Medium | Lockout duration: 30 mins | TS_LOGIN_004 | TC_LOGIN_011, TC_LOGIN_012 | 2 | Complete | 2 | 0 | - | - |
| 5 | REQ_AUTH_005 | User shall stay logged in with "Remember Me" option | Low | Session: 30 days | TS_LOGIN_005 | TC_LOGIN_013, TC_LOGIN_014 | 2 | Complete | 1 | 1 | BUG-102 | Cookie not persisting |
| 6 | REQ_AUTH_006 | System shall support social login (Google, Facebook) | Medium | OAuth 2.0 integration | TS_LOGIN_006 | TC_LOGIN_015, TC_LOGIN_016, TC_LOGIN_017, TC_LOGIN_018 | 4 | Pending | 0 | 0 | - | Waiting for OAuth setup |

---

### Summary Statistics

| Metric | Count | Percentage |
|--------|-------|------------|
| **Total Requirements** | 6 | 100% |
| **Requirements Covered** | 6 | 100% |
| **Requirements Not Covered** | 0 | 0% |
| **Total Test Cases** | 18 | - |
| **Test Cases Executed** | 14 | 77.8% |
| **Test Cases Pending** | 4 | 22.2% |
| **Test Cases Passed** | 12 | 85.7% |
| **Test Cases Failed** | 2 | 14.3% |
| **Total Defects** | 2 | - |

---

### Coverage Analysis

```
Requirement Coverage
═══════════════════════════════════════════════════════
Covered   [████████████████████████████████████████] 100%
Not Covered [                                        ] 0%

Test Execution Status
═══════════════════════════════════════════════════════
Executed  [████████████████████████████████        ] 77.8%
Pending   [████████                                ] 22.2%
```

---

## Bi-Directional Traceability

### Forward Traceability (Requirement → Test)

*Ensures every requirement has test coverage*

| Requirement | → | Test Scenarios | → | Test Cases |
|-------------|---|----------------|---|------------|
| REQ_AUTH_001 | → | TS_LOGIN_001 | → | TC_LOGIN_001, TC_LOGIN_002, TC_LOGIN_003 |
| REQ_AUTH_002 | → | TS_LOGIN_002 | → | TC_LOGIN_004, TC_LOGIN_005, TC_LOGIN_006, TC_LOGIN_007 |

### Backward Traceability (Test → Requirement)

*Ensures every test maps to a requirement (no orphan tests)*

| Test Case | → | Test Scenario | → | Requirement |
|-----------|---|---------------|---|-------------|
| TC_LOGIN_001 | → | TS_LOGIN_001 | → | REQ_AUTH_001 |
| TC_LOGIN_004 | → | TS_LOGIN_002 | → | REQ_AUTH_002 |

---

## RTM Types

### 1. Forward Traceability Matrix
- Maps requirements TO test cases
- Purpose: Ensure all requirements are tested
- Question answered: "Is this requirement tested?"

### 2. Backward Traceability Matrix
- Maps test cases TO requirements
- Purpose: Ensure no unnecessary tests
- Question answered: "Why does this test exist?"

### 3. Bi-Directional Traceability Matrix
- Both forward and backward
- Purpose: Complete traceability
- Most comprehensive approach

---

## Creating RTM: Step-by-Step

### Step 1: Gather Requirements
```
- Collect all requirements from SRS/User Stories
- Assign unique Req IDs
- Note priority for each
```

### Step 2: Create Test Scenarios
```
- For each requirement, identify test scenarios
- Assign unique Scenario IDs
- Link to requirement
```

### Step 3: Create Test Cases
```
- For each scenario, write test cases
- Assign unique TC IDs
- Link to scenario and requirement
```

### Step 4: Execute and Update
```
- Execute test cases
- Update status (Pass/Fail)
- Link any defects found
```

### Step 5: Analyze Coverage
```
- Calculate coverage percentage
- Identify gaps
- Report to stakeholders
```

---

## RTM in Excel Format

### Column Headers

| Column | Content | Example |
|--------|---------|---------|
| A | Serial Number | 1, 2, 3... |
| B | Requirement ID | REQ_001 |
| C | Requirement Description | User login |
| D | Requirement Priority | High/Medium/Low |
| E | Test Scenario ID | TS_001 |
| F | Test Case ID(s) | TC_001, TC_002 |
| G | Number of Test Cases | 2 |
| H | Designed By | Name |
| I | Execution Status | Pass/Fail/Pending |
| J | Executed By | Name |
| K | Execution Date | DD/MM/YYYY |
| L | Defect ID(s) | BUG-101 |
| M | Comments | Notes |

---

## RTM Best Practices

### ✅ DO

1. **Start early**: Create RTM during test planning
2. **Keep it updated**: Update after each execution
3. **Use unique IDs**: Consistent naming convention
4. **Include all levels**: Unit, Integration, System, UAT
5. **Link defects**: Connect bugs to failed test cases
6. **Review regularly**: Weekly RTM review meetings

### ❌ DON'T

1. **Don't skip requirements**: Every req needs coverage
2. **Don't create orphan tests**: Every test needs a requirement
3. **Don't forget to update**: Outdated RTM is useless
4. **Don't make it too complex**: Keep it maintainable

---

## Coverage Calculations

### Requirement Coverage
```
Coverage % = (Requirements with Test Cases / Total Requirements) × 100

Example: 6 requirements, all have test cases
Coverage = (6/6) × 100 = 100%
```

### Test Execution Coverage
```
Execution % = (Executed Test Cases / Total Test Cases) × 100

Example: 18 total TC, 14 executed
Execution = (14/18) × 100 = 77.8%
```

### Pass Rate
```
Pass Rate % = (Passed Test Cases / Executed Test Cases) × 100

Example: 14 executed, 12 passed
Pass Rate = (12/14) × 100 = 85.7%
```

---

## RTM Tools

| Tool | Type | RTM Feature |
|------|------|-------------|
| **Jira + Xray** | Commercial | Built-in traceability |
| **TestRail** | Commercial | Requirement linking |
| **Azure DevOps** | Commercial | Work item linking |
| **Excel/Sheets** | Free | Manual tracking |
| **Zephyr** | Commercial | Full traceability |

---

## Interview Questions on RTM

**Q: "What is RTM and why is it important?"**
> "RTM is Requirements Traceability Matrix - a document that maps requirements to test cases. It's important because it ensures 100% requirement coverage, helps with impact analysis when requirements change, and provides an audit trail proving all requirements were tested."

**Q: "What is the difference between forward and backward traceability?"**
> "Forward traceability maps requirements TO test cases - ensuring all requirements are tested. Backward traceability maps test cases TO requirements - ensuring we don't have orphan tests without a valid requirement."

**Q: "How do you use RTM in your testing?"**
> "I create RTM during test planning by listing all requirements with unique IDs. Then I link test scenarios and test cases to each requirement. During execution, I update pass/fail status and link any defects. This helps me track coverage and report gaps to stakeholders."

**Q: "What happens if you find a test case with no linked requirement?"**
> "That's an 'orphan' test case. I would investigate - either the requirement is missing from the RTM and needs to be added, or the test case is unnecessary and should be reviewed for removal. Every test should trace back to a business need."

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────┐
│                  RTM QUICK REFERENCE                │
├─────────────────────────────────────────────────────┤
│ PURPOSE: Map Requirements ↔ Tests ↔ Defects         │
│                                                     │
│ KEY COLUMNS:                                        │
│ • Req ID          • Test Case ID                   │
│ • Requirement     • Execution Status               │
│ • Priority        • Defect ID                      │
│ • Test Scenario   • Comments                       │
│                                                     │
│ TRACEABILITY TYPES:                                 │
│ • Forward:  Requirement → Test (coverage)          │
│ • Backward: Test → Requirement (no orphans)        │
│ • Bi-directional: Both (recommended)               │
│                                                     │
│ KEY METRICS:                                        │
│ • Requirement Coverage %                           │
│ • Test Execution %                                 │
│ • Pass Rate %                                      │
│                                                     │
│ UPDATE: After each test execution                  │
└─────────────────────────────────────────────────────┘
```

---

*Template Version: 1.0 | Ready for Portfolio*