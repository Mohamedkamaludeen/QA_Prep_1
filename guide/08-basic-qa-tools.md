# 8️⃣ Basic QA Tools

Familiarity with common tools shows you're ready to work. Here's what you need to know.

---

## Jira

### What is Jira?

**Jira** is the most popular project management and issue tracking tool. Teams use it to track work, report bugs, and manage agile projects.

### Why QA Uses Jira

1. **Report bugs** with details and evidence
2. **Track bug status** through lifecycle
3. **View sprint work** (stories, tasks)
4. **Communicate** with developers
5. **Document** test-related information

### Key Jira Concepts

#### Issue Types

| Type | Purpose | QA Usage |
|------|---------|----------|
| **Bug** | Report defects | Primary for QA |
| **Story** | User feature | Test these features |
| **Task** | Work item | Test planning, documentation |
| **Epic** | Large feature | Group of related stories |
| **Sub-task** | Part of bigger issue | Test case tasks |

#### Issue Fields

| Field | Purpose | Example |
|-------|---------|---------|
| Summary | Brief description | "Login fails with valid credentials" |
| Description | Full details | Steps, expected, actual |
| Priority | Urgency | P0, P1, P2 |
| Severity | Impact | Critical, Major, Minor |
| Assignee | Who's responsible | Developer name |
| Reporter | Who found it | Your name |
| Status | Current state | Open, In Progress, Done |
| Labels | Categorization | regression, production |
| Attachments | Evidence | Screenshots, logs |
| Environment | Where found | Staging, Chrome, Windows |

### Writing a Good Bug in Jira

#### Bad Bug Report ❌
```
Summary: Login broken
Description: Can't login
```

#### Good Bug Report ✓
```
Summary: Login returns "Server Error" for valid credentials on Chrome

Priority: P1
Severity: Critical
Environment: Staging (staging.example.com), Chrome 120, Windows 11
Build: v2.4.1

Description:
PRECONDITIONS:
- User account exists: testuser@example.com
- Password: TestPass123!

STEPS TO REPRODUCE:
1. Navigate to https://staging.example.com/login
2. Enter email: testuser@example.com
3. Enter password: TestPass123!
4. Click "Sign In" button

EXPECTED RESULT:
User should be logged in and redirected to dashboard

ACTUAL RESULT:
- Error message displayed: "500 Internal Server Error"
- User remains on login page
- Console shows: "POST /api/auth/login 500"

ADDITIONAL INFO:
- Works on Firefox (same credentials)
- Started after build v2.4.1 deployment
- Affects all users on Chrome

ATTACHMENTS:
- screenshot-error.png
- console-logs.txt
- network-trace.har
```

### Bug Workflow in Jira

```
┌──────────┐
│   NEW    │ ← QA creates bug
└────┬─────┘
     │ Triaged
     ▼
┌──────────┐
│   OPEN   │ ← Assigned to developer
└────┬─────┘
     │ Dev starts
     ▼
┌───────────────┐
│ IN PROGRESS   │ ← Developer working
└────┬──────────┘
     │ Dev completes
     ▼
┌──────────────┐
│   IN TEST    │ ← Ready for QA verification
└────┬─────────┘
     │
     ├─────────────────┐
     ▼                 ▼
┌──────────┐     ┌──────────┐
│  DONE    │     │ REOPENED │ ← Fix didn't work
└──────────┘     └──────────┘
```

### Jira Tips for QA

1. **Search effectively**: Use JQL (Jira Query Language)
   ```
   project = ECOM AND type = Bug AND status != Done AND reporter = currentUser()
   ```

2. **Link related issues**: Connect related bugs to their parent story

3. **Use @mentions**: Tag developers or team members for attention

4. **Add watchers**: Get notifications on important bugs

5. **Create filters**: Save frequent searches for quick access

---

## TestRail

### What is TestRail?

**TestRail** is a test case management tool. It helps organize, execute, and track test cases and results.

### Why Use TestRail

1. **Organize test cases** in structured suites
2. **Execute test runs** and track pass/fail
3. **Link to requirements** for traceability
4. **Generate reports** on testing progress
5. **Integrate with Jira** to link defects

### Key TestRail Concepts

#### Structure

```
PROJECT
└── SUITE (e.g., Regression Suite)
    └── SECTION (e.g., Authentication)
        └── TEST CASE (e.g., Valid Login)
```

#### Test Case in TestRail

| Field | Description |
|-------|-------------|
| Title | Brief test name |
| Section | Category/module |
| Type | Functional, Regression, Smoke |
| Priority | Critical, High, Medium, Low |
| Preconditions | Setup required |
| Steps | Detailed actions |
| Expected Result | What should happen |

#### Test Run

A **Test Run** is an execution of a test suite or selected cases.

| Status | Meaning |
|--------|---------|
| Passed | Test succeeded |
| Failed | Test failed (log defect) |
| Blocked | Can't execute (blocker exists) |
| Retest | Needs to be run again |
| Untested | Not yet executed |

### TestRail Workflow

1. **Create test cases** in suites and sections
2. **Create test run** (select cases to execute)
3. **Execute tests** and mark results
4. **Log defects** for failures (links to Jira)
5. **Generate reports** for stakeholders

### Metrics from TestRail

```
TEST EXECUTION SUMMARY
────────────────────────────────────
Total Cases:     150
Passed:          135 (90%)
Failed:            8 (5%)
Blocked:           4 (3%)
Untested:          3 (2%)

Defects Logged:   8
────────────────────────────────────
```

---

## Postman (Expanded)

### Beyond Basics

Already covered in API Testing section. Here are additional tips:

### Collections Best Practices

```
📁 E-commerce API Tests
│
├── 📁 Setup (run first)
│   └── 📝 Get Auth Token
│
├── 📁 01-Users
│   ├── 📝 Create User
│   ├── 📝 Get User
│   ├── 📝 Update User
│   └── 📝 Delete User
│
├── 📁 02-Products
│   ├── 📝 List Products
│   ├── 📝 Search Products
│   └── 📝 Get Product Details
│
├── 📁 03-Orders
│   ├── 📝 Create Order
│   ├── 📝 Get Order
│   └── 📝 Cancel Order
│
└── 📁 Cleanup (run last)
    └── 📝 Delete Test Data
```

### Chaining Requests

Use environment variables to pass data between requests:

**Request 1 (Create User) - Tests tab:**
```javascript
// Save created user ID for later requests
var response = pm.response.json();
pm.environment.set("userId", response.id);
pm.environment.set("userEmail", response.email);
```

**Request 2 (Get User) - URL:**
```
GET {{base_url}}/users/{{userId}}
```

### Data-Driven Testing

**CSV file (users.csv):**
```csv
email,name,password
user1@test.com,User One,Pass123!
user2@test.com,User Two,Pass456!
user3@test.com,User Three,Pass789!
```

**Request body:**
```json
{
  "email": "{{email}}",
  "name": "{{name}}",
  "password": "{{password}}"
}
```

**Collection Runner:**
1. Select collection
2. Select data file (CSV)
3. Run—executes once for each row

### Pre-request Scripts

Run JavaScript before request is sent:

```javascript
// Generate unique email for each run
var timestamp = new Date().getTime();
pm.environment.set("uniqueEmail", "test_" + timestamp + "@example.com");

// Generate random data
pm.environment.set("randomName", "User_" + Math.random().toString(36).substring(7));
```

---

## Git Basics

### What is Git?

**Git** is a version control system that tracks changes to files. Teams use it to collaborate on code without overwriting each other's work.

### Why QA Needs Git

1. **Access test code** (if automation exists)
2. **Version control test artifacts** (scripts, data)
3. **Collaborate** with team on test projects
4. **Understand developer workflow** (branches, PRs)
5. **Trigger test runs** in CI/CD pipelines

### Key Concepts

| Concept | Description |
|---------|-------------|
| Repository (Repo) | Project folder tracked by Git |
| Commit | Snapshot of changes |
| Branch | Independent line of development |
| Merge | Combine branches |
| Pull Request (PR) | Request to merge changes |
| Clone | Copy repository locally |
| Push | Upload local commits to remote |
| Pull | Download remote changes locally |

### Basic Git Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                     GIT WORKFLOW                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. CLONE repository                                        │
│     git clone https://github.com/company/repo.git           │
│                                                             │
│  2. CREATE branch for your work                             │
│     git checkout -b feature/add-login-tests                 │
│                                                             │
│  3. MAKE changes to files                                   │
│     (edit test files)                                       │
│                                                             │
│  4. STAGE changes                                           │
│     git add .                                               │
│                                                             │
│  5. COMMIT changes with message                             │
│     git commit -m "Add login test cases"                    │
│                                                             │
│  6. PUSH to remote                                          │
│     git push origin feature/add-login-tests                 │
│                                                             │
│  7. CREATE Pull Request (in GitHub/GitLab)                  │
│     Request review and merge                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Essential Git Commands

```bash
# Clone a repository
git clone https://github.com/company/project.git

# Check current status
git status

# See which branch you're on
git branch

# Create and switch to new branch
git checkout -b feature/my-new-branch

# Switch to existing branch
git checkout main

# Stage all changes
git add .

# Stage specific file
git add test_login.py

# Commit with message
git commit -m "Add test cases for login feature"

# Push to remote
git push origin feature/my-new-branch

# Pull latest changes
git pull origin main

# See commit history
git log --oneline

# Discard local changes to a file
git checkout -- filename.py
```

### Branch Naming Conventions

```
feature/add-login-tests    → New feature/tests
bugfix/fix-flaky-test      → Bug fix
hotfix/critical-test-fix   → Urgent fix
test/experiment-approach   → Experimental
```

### Pull Request (PR) Process

1. **Create PR** from your branch to main/develop
2. **Describe changes** in PR description
3. **Request reviewers** (team members)
4. **Address feedback** (make more commits if needed)
5. **Merge** when approved
6. **Delete branch** after merge

### Git for QA: Practical Scenarios

**Scenario 1**: Add new test file
```bash
git checkout -b test/add-cart-tests
# Create your test file
git add tests/test_cart.py
git commit -m "Add cart functionality test cases"
git push origin test/add-cart-tests
# Create PR in GitHub/GitLab
```

**Scenario 2**: Update test data
```bash
git checkout main
git pull origin main
git checkout -b fix/update-test-data
# Update files
git add test_data/users.json
git commit -m "Update test user data with new fields"
git push origin fix/update-test-data
```

**Scenario 3**: Get latest test code
```bash
git checkout main
git pull origin main
```

---

## CI/CD Basics (Awareness)

### What is CI/CD?

**CI (Continuous Integration)**: Automatically building and testing code when developers push changes.

**CD (Continuous Delivery/Deployment)**: Automatically deploying code to staging/production.

### Why QA Should Know CI/CD

1. **Tests run automatically** in pipelines
2. **Faster feedback** on build quality
3. **Understand when/how tests execute**
4. **Debug pipeline failures**
5. **Contribute to automation** that runs in CI

### Typical CI/CD Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                      CI/CD PIPELINE                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEVELOPER                                                      │
│  pushes code                                                    │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐         │
│  │  BUILD  │ → │  UNIT   │ → │  API    │ → │   UI    │         │
│  │         │   │  TESTS  │   │  TESTS  │   │  TESTS  │         │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘         │
│       │             │              │             │               │
│       ▼             ▼              ▼             ▼               │
│       ─────────────────────────────────────────────             │
│                          │                                      │
│              All pass?   │                                      │
│              ┌───────────┴───────────┐                          │
│              │                       │                          │
│           YES ▼                   NO ▼                          │
│      ┌────────────┐          ┌────────────┐                     │
│      │  DEPLOY    │          │   FAIL     │                     │
│      │  to Staging│          │  + NOTIFY  │                     │
│      └────────────┘          └────────────┘                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Common CI/CD Tools

| Tool | Description |
|------|-------------|
| Jenkins | Open-source automation server |
| GitHub Actions | CI/CD built into GitHub |
| GitLab CI | CI/CD built into GitLab |
| Azure DevOps | Microsoft's CI/CD platform |
| CircleCI | Cloud-based CI/CD |

### QA Role in CI/CD

1. **Write automatable tests** that can run in pipeline
2. **Maintain test stability** (fix flaky tests)
3. **Monitor test results** in pipeline dashboards
4. **Investigate failures** (is it test bug or code bug?)
5. **Optimize test suite** for faster feedback

---

## Tool Comparison Summary

| Tool | Primary Use | QA Application |
|------|-------------|----------------|
| **Jira** | Issue tracking | Bug reporting, sprint tracking |
| **TestRail** | Test management | Test cases, runs, reports |
| **Postman** | API testing | API test design and execution |
| **Git** | Version control | Test code, collaboration |
| **Jenkins/CI** | Automation | Automated test execution |

---

## Quick Reference Card

```
┌───────────────────────────────────────────────────────────────┐
│                       BASIC QA TOOLS                          │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  JIRA:                                                        │
│  • Create detailed bug reports                                │
│  • Track through lifecycle                                    │
│  • Link to stories/requirements                               │
│  • Use JQL for searching                                      │
│                                                               │
│  TESTRAIL:                                                    │
│  • Organize cases in suites/sections                          │
│  • Create test runs                                           │
│  • Track Pass/Fail/Blocked                                    │
│  • Generate coverage reports                                  │
│                                                               │
│  POSTMAN:                                                     │
│  • Organize in collections                                    │
│  • Use environments for variables                             │
│  • Write test assertions                                      │
│  • Chain requests with variables                              │
│                                                               │
│  GIT:                                                         │
│  • clone → branch → edit → add → commit → push → PR           │
│  • Pull latest: git pull origin main                          │
│  • Create branch: git checkout -b feature/name                │
│                                                               │
│  CI/CD:                                                       │
│  • Tests run automatically on code push                       │
│  • Build → Unit Tests → API Tests → UI Tests → Deploy         │
│  • QA monitors results and fixes flaky tests                  │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```
