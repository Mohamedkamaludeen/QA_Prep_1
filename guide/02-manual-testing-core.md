# 2️⃣ Manual Testing (CORE)

This is the MOST IMPORTANT section for freshers. Master this completely.

---

## Black-Box Testing

### What is Black-Box Testing?

**Definition**: Testing the software without knowing or looking at the internal code. You only see inputs and outputs—like a "black box."

**Analogy**: Testing a vending machine. You put money in, press a button, and check if the right item comes out. You don't need to know how the machine works internally.

### Why Black-Box Testing?

1. **User perspective**: Real users don't see code; they see the interface
2. **Unbiased testing**: No assumptions based on implementation
3. **Requirement-based**: Tests directly from specifications
4. **No coding needed**: Accessible to non-programmers

### How to Do Black-Box Testing

1. Read and understand requirements
2. Identify inputs and expected outputs
3. Design test cases for various scenarios
4. Execute tests without looking at code
5. Compare actual results with expected results

### Types of Black-Box Techniques

1. **Equivalence Partitioning** (covered below)
2. **Boundary Value Analysis** (covered below)
3. **Decision Table Testing** (covered below)
4. **State Transition Testing**
5. **Error Guessing**

### Real-Life Example: Login Form (Black-Box)

**Requirements**:
- Email must be valid format
- Password must be 8-20 characters
- Show appropriate error messages

**Black-Box Tests** (without seeing code):
| Test | Input | Expected Output |
|------|-------|-----------------|
| Valid login | valid@email.com, ValidPass1 | Dashboard loads |
| Invalid email format | notanemail | Error: "Invalid email format" |
| Short password | valid@email.com, short | Error: "Password must be 8-20 characters" |
| Empty email | (empty), ValidPass1 | Error: "Email is required" |
| Wrong credentials | valid@email.com, WrongPass1 | Error: "Invalid credentials" |

### Interview Q&A

**Q: What is black-box testing?**
> A: Black-box testing is testing software functionality without knowledge of internal code. I focus on inputs and expected outputs based on requirements. It's called black-box because the internal workings are hidden—I test from the user's perspective. Techniques include equivalence partitioning, boundary value analysis, and decision tables.

**Q: Advantages of black-box testing?**
> A: 
> - Tests from user perspective
> - No programming knowledge required
> - Unbiased—tester has no code assumptions
> - Effective for finding requirement gaps
> - Can be done as soon as UI/API is ready

---

## White-Box Testing (Basic Understanding)

### What is White-Box Testing?

**Definition**: Testing with knowledge of internal code structure. You can see inside the "box" and test based on code paths.

**Analogy**: A mechanic testing a car engine by checking each component, knowing exactly how they connect.

### Why Know About White-Box Testing?

As a fresher, you may not do white-box testing, but understanding it helps you:
- Communicate with developers
- Understand code coverage concepts
- Appreciate different testing perspectives

### Types of White-Box Testing

1. **Statement Coverage**: Every line of code executed at least once
2. **Branch Coverage**: Every decision (if/else) tested both ways
3. **Path Coverage**: Every possible path through code tested

### Example: Code Coverage

```python
def calculate_discount(price, is_member):
    if price > 100:           # Branch 1
        if is_member:         # Branch 2
            return price * 0.8  # 20% off
        else:
            return price * 0.9  # 10% off
    else:
        return price          # No discount
```

**To achieve 100% branch coverage**:
1. price=150, is_member=True → Tests Branch 1 (True), Branch 2 (True)
2. price=150, is_member=False → Tests Branch 1 (True), Branch 2 (False)
3. price=50 → Tests Branch 1 (False)

### Interview Q&A

**Q: Difference between black-box and white-box testing?**
> A: 
> | Aspect | Black-Box | White-Box |
> |--------|-----------|-----------|
> | Code knowledge | Not required | Required |
> | Perspective | User/External | Developer/Internal |
> | Based on | Requirements | Code structure |
> | Techniques | BVA, EP, Decision Tables | Code coverage |
> | Done by | Testers | Developers/SDET |

---

## Functional Testing

### What is Functional Testing?

**Definition**: Testing that verifies each function of the software works according to requirements.

**Focus**: WHAT the system does (not how fast or how secure—that's non-functional)

### Types of Functional Testing

1. **Unit Testing**: Individual components (usually by developers)
2. **Integration Testing**: Combined components work together
3. **System Testing**: Complete system end-to-end
4. **User Acceptance Testing (UAT)**: Real users verify it meets needs

### How to Do Functional Testing

1. **Understand requirements**: Read specs, acceptance criteria
2. **Identify functions**: List all features to test
3. **Design test cases**: Positive, negative, edge cases
4. **Prepare test data**: Valid and invalid inputs
5. **Execute tests**: Run and document results
6. **Report defects**: Log any failures

### Real-Life Example: E-commerce Cart

**Functions to test**:
- Add item to cart
- Remove item from cart
- Update quantity
- View cart total
- Apply coupon
- Proceed to checkout

**Sample Functional Tests for "Add to Cart"**:

| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| TC01 | Add single item | 1. Browse product 2. Click "Add to Cart" | Item appears in cart with qty 1 |
| TC02 | Add same item twice | 1. Add item 2. Add same item again | Cart shows qty 2 for that item |
| TC03 | Add item when logged out | 1. Logout 2. Add item to cart | Item added; cart persists after login |
| TC04 | Add out-of-stock item | 1. Find out-of-stock item 2. Try to add | Button disabled or error message |
| TC05 | Add with quantity | 1. Select qty 3 2. Click Add | Item added with qty 3 |

### Interview Q&A

**Q: What is functional testing?**
> A: Functional testing verifies that software functions work according to requirements. I test what the system does—each feature, button, and workflow—ensuring it behaves as specified. It includes positive cases (valid inputs), negative cases (invalid inputs), and edge cases.

**Q: Give an example of functional testing you would do.**
> A: For a login feature, I'd test: valid credentials work, invalid credentials show error, empty fields show validation messages, forgot password flow works, remember me persists session, and account lockout after failed attempts. Each test verifies a specific function against requirements.

---

## Regression Testing

### What is Regression Testing?

**Definition**: Re-testing existing functionality after code changes to ensure nothing broke.

**Key Concept**: "Regression" means going backward—we check that new changes didn't cause old features to fail.

### Why Regression Testing?

**Real scenario**: Developer fixes a bug in checkout. The fix accidentally breaks the cart total calculation. Regression testing catches this.

### When to Do Regression Testing

- After bug fixes
- After new features added
- After code refactoring
- After environment changes
- Before every release

### How to Build a Regression Suite

1. **Identify critical paths**: Most important user journeys
2. **Include previously broken areas**: Bug-prone modules
3. **Cover integration points**: Where systems connect
4. **Prioritize by risk**: High-impact features first

### Regression Test Selection Strategies

1. **Retest All**: Run entire test suite (thorough but slow)
2. **Selective**: Run tests related to changed areas
3. **Risk-based**: Prioritize high-risk features
4. **Hybrid**: Critical tests always + selective for changes

### Real-Life Example: Payment Module Change

**Change**: Updated payment gateway integration

**Regression Tests to Run**:
- ✅ All payment tests (directly affected)
- ✅ Checkout flow (uses payment)
- ✅ Order confirmation (depends on payment)
- ✅ Refund processing (uses payment)
- ✅ Cart calculations (may be affected)
- ⏭️ User profile (not related—skip)
- ⏭️ Search functionality (not related—skip)

### Interview Q&A

**Q: What is regression testing?**
> A: Regression testing is re-executing tests on existing functionality after code changes to ensure nothing broke. When developers modify code—fixing bugs or adding features—there's risk of unintended side effects. Regression testing catches these issues before release.

**Q: How do you decide what to include in regression?**
> A: I prioritize based on risk:
> 1. Critical business flows (login, payment, checkout)
> 2. Areas directly affected by the change
> 3. Integration points between modules
> 4. Previously defect-prone areas
> 5. High-usage features
> 
> I balance thoroughness with time constraints using risk-based selection.

---

## Smoke Testing vs Sanity Testing

### Smoke Testing

**What**: Quick, broad testing of critical functions to verify if build is stable enough for further testing.

**Analogy**: When you turn on a new electronic device, you first check if it powers on and doesn't smoke (hence "smoke test"). Basic check before detailed testing.

**When**: After every new build/deployment

**Characteristics**:
- Shallow but wide coverage
- Tests critical paths only
- Quick to execute (15-30 minutes)
- Build acceptance/rejection decision
- Usually documented test cases

**Example Smoke Tests for E-commerce**:
1. ✓ Homepage loads
2. ✓ User can log in
3. ✓ Search returns results
4. ✓ Product page displays
5. ✓ Add to cart works
6. ✓ Checkout page loads
7. ✓ Payment goes through

**If any fail**: Reject build, send back to development

### Sanity Testing

**What**: Focused, narrow testing of specific functionality after minor changes.

**Analogy**: After a car's brake repair, you specifically test the brakes thoroughly—not the entire car.

**When**: After bug fixes or minor changes

**Characteristics**:
- Deep but narrow coverage
- Tests specific changed area
- Quick to execute
- Verifies fix works
- Often ad-hoc, less documented

**Example Sanity Tests**:
*Bug Fixed: "Coupon code not applying 15% discount"*

1. ✓ Apply 15% coupon—discount shows correctly
2. ✓ Apply coupon to different products
3. ✓ Apply coupon with other discounts
4. ✓ Remove and reapply coupon
5. ✓ Check coupon in cart and checkout

### Key Differences

| Aspect | Smoke Testing | Sanity Testing |
|--------|---------------|----------------|
| Coverage | Wide, shallow | Narrow, deep |
| Purpose | Build stable? | Specific fix works? |
| When | After new build | After minor changes |
| Documentation | Usually scripted | Often ad-hoc |
| Focus | Critical paths | Changed area |
| Decision | Accept/Reject build | Proceed/Investigate |

### Interview Q&A

**Q: Difference between smoke and sanity testing?**
> A: Smoke testing is wide and shallow—I quickly test all critical functions to verify if a new build is stable enough for detailed testing. It's like a build acceptance check.
> 
> Sanity testing is narrow and deep—after a specific bug fix or change, I thoroughly test that particular area to ensure the fix works without extensive regression.
> 
> Smoke = "Does the whole house have electricity?"
> Sanity = "Does the repaired light switch work?"

---

## Exploratory Testing

### What is Exploratory Testing?

**Definition**: Simultaneous learning, test design, and test execution without pre-written test cases.

**Key Concept**: You explore the application, learn its behavior, and design tests on the fly based on what you discover.

### Why Exploratory Testing?

1. **Finds unexpected bugs**: Pre-written cases only test expected scenarios
2. **Faster feedback**: No time spent writing detailed cases first
3. **Uses tester intelligence**: Leverages experience and intuition
4. **Adapts in real-time**: Tests evolve as you learn
5. **Discovers usability issues**: Real user perspective

### How to Do Exploratory Testing

**1. Use Charters (Time-boxed missions)**
```
Charter: Explore the checkout process focusing on payment failures
Time: 30 minutes
Areas: Payment form, error handling, retry mechanisms
```

**2. Take Notes Continuously**
- What you tested
- What you found
- Ideas for more testing
- Questions that arose

**3. Apply Heuristics (Testing tricks)**
- CRUD: Create, Read, Update, Delete
- Goldilocks: Too big, too small, just right
- Follow the data: Where does input go?

### Session-Based Exploratory Testing

**Session**: Time-boxed period (60-90 minutes) with specific charter

**Structure**:
1. **Charter**: What to explore and why
2. **Time-box**: Fixed duration
3. **Notes**: Continuous documentation
4. **Debrief**: Share findings with team

### Real-Life Example: Exploring File Upload

**Charter**: Explore file upload feature for edge cases and errors
**Time**: 45 minutes

**Exploration Path**:
1. Upload normal image → Works ✓
2. What file types allowed? Try PDF → Works
3. Try .exe file → Error message shown ✓
4. Try very large file (100MB) → Times out, no message ✗ **BUG!**
5. Try file with special characters in name → Works
6. Try upload with no file selected → Good error ✓
7. Cancel upload midway → Page breaks ✗ **BUG!**
8. Upload same file twice → Duplicate created, no warning ✗ **BUG?**
9. Upload during poor network → Stuck at 50%, no retry option ✗ **BUG!**

**Findings**: 4 potential bugs discovered that wouldn't be in standard test cases

### Interview Q&A

**Q: What is exploratory testing?**
> A: Exploratory testing is simultaneously learning about the application, designing tests, and executing them—without pre-written test cases. I use charters (focused missions) within time-boxes to explore features, applying heuristics and experience to find unexpected bugs. It's particularly effective for finding issues that scripted tests miss.

**Q: When would you use exploratory testing?**
> A: I use exploratory testing when:
> - Requirements are incomplete or unclear
> - Time is limited and scripted tests aren't ready
> - New feature needs quick feedback
> - Looking for usability issues
> - Trying to find bugs in bug-prone areas
> - After scripted testing to dig deeper

---

## Test Case Design Techniques

### Boundary Value Analysis (BVA)

#### What is BVA?

**Definition**: Testing at the boundaries/edges of input ranges where bugs are most likely to occur.

**Why**: Errors often happen at limits. Off-by-one errors are extremely common.

#### How to Apply BVA

For a range [min, max], test:
1. **Minimum value** (min)
2. **Just above minimum** (min + 1)
3. **Just below maximum** (max - 1)
4. **Maximum value** (max)
5. **Just below minimum** (min - 1) — invalid
6. **Just above maximum** (max + 1) — invalid

#### Real-Life Example: Age Field (18-65 allowed)

| Test | Value | Expected | Boundary Type |
|------|-------|----------|---------------|
| TC1 | 17 | Rejected | Below minimum |
| TC2 | 18 | Accepted | Minimum |
| TC3 | 19 | Accepted | Above minimum |
| TC4 | 64 | Accepted | Below maximum |
| TC5 | 65 | Accepted | Maximum |
| TC6 | 66 | Rejected | Above maximum |

#### Interview Example: Password Length (8-20 characters)

**Question**: "Design test cases for password field accepting 8-20 characters"

**Answer using BVA**:
| Test | Length | Password Example | Expected |
|------|--------|------------------|----------|
| TC1 | 7 chars | Pass123 | Rejected—too short |
| TC2 | 8 chars | Pass1234 | Accepted—minimum |
| TC3 | 9 chars | Pass12345 | Accepted |
| TC4 | 19 chars | Pass1234567890123 | Accepted |
| TC5 | 20 chars | Pass12345678901234 | Accepted—maximum |
| TC6 | 21 chars | Pass123456789012345 | Rejected—too long |

---

### Equivalence Partitioning (EP)

#### What is EP?

**Definition**: Dividing input data into groups (partitions) where all values in a partition should behave the same way. Test one value from each partition.

**Why**: Reduces number of test cases while maintaining coverage. If one value in partition works, others should too.

#### How to Apply EP

1. Identify input field
2. Determine valid and invalid partitions
3. Select one representative value from each partition
4. Create test case for each

#### Real-Life Example: Discount by Age

**Requirement**: 
- Age 0-12: Child discount (50%)
- Age 13-59: Regular price
- Age 60+: Senior discount (30%)
- Negative or non-numeric: Error

**Equivalence Partitions**:
| Partition | Range | Representative Value | Expected |
|-----------|-------|---------------------|----------|
| Invalid (negative) | < 0 | -5 | Error |
| Child | 0-12 | 7 | 50% discount |
| Regular | 13-59 | 35 | Regular price |
| Senior | 60+ | 70 | 30% discount |
| Invalid (non-numeric) | Letters | "abc" | Error |

**Test Cases** (5 instead of testing every age):
1. Age = -5 → Error
2. Age = 7 → 50% discount
3. Age = 35 → Regular price
4. Age = 70 → 30% discount
5. Age = "abc" → Error

#### Combining EP with BVA

For thorough testing, combine both techniques:

**Age field (0-12 child, 13-59 regular, 60+ senior)**:

| Test | Value | Technique | Expected |
|------|-------|-----------|----------|
| TC1 | -1 | BVA (below 0) | Error |
| TC2 | 0 | BVA (min valid) | Child discount |
| TC3 | 7 | EP (child partition) | Child discount |
| TC4 | 12 | BVA (child max) | Child discount |
| TC5 | 13 | BVA (regular min) | Regular price |
| TC6 | 35 | EP (regular partition) | Regular price |
| TC7 | 59 | BVA (regular max) | Regular price |
| TC8 | 60 | BVA (senior min) | Senior discount |
| TC9 | 75 | EP (senior partition) | Senior discount |

---

### Decision Table Testing

#### What is Decision Table?

**Definition**: A technique for testing combinations of inputs (conditions) and their corresponding outputs (actions).

**Why**: When business logic has multiple conditions that combine in different ways, decision tables ensure all combinations are tested.

#### How to Create Decision Table

1. List all conditions (inputs)
2. List all actions (outputs)
3. Create columns for each combination
4. Mark which actions occur for each condition combination

#### Real-Life Example: Loan Approval

**Conditions**:
- Credit Score: Good (G) or Bad (B)
- Income: High (H) or Low (L)
- Existing Debt: Yes (Y) or No (N)

**Decision Table**:

| Rule | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|------|---|---|---|---|---|---|---|---|
| **Conditions** |
| Credit Score | G | G | G | G | B | B | B | B |
| Income | H | H | L | L | H | H | L | L |
| Existing Debt | N | Y | N | Y | N | Y | N | Y |
| **Actions** |
| Approve | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ |
| Interest Rate | Low | Med | Med | - | High | - | - | - |

**Test Cases from Table**:
- TC1: Good credit + High income + No debt → Approve, Low rate
- TC2: Good credit + High income + Has debt → Approve, Medium rate
- TC3: Good credit + Low income + No debt → Approve, Medium rate
- TC4: Good credit + Low income + Has debt → Reject
- TC5: Bad credit + High income + No debt → Approve, High rate
- TC6-8: Bad credit + various → Reject

#### Interview Q&A

**Q: Explain BVA with an example.**
> A: Boundary Value Analysis tests at the edges of valid ranges where bugs are most likely. For a password field accepting 8-20 characters, I'd test: 7 characters (below min—should fail), 8 characters (at min—should pass), 20 characters (at max—should pass), 21 characters (above max—should fail). This catches off-by-one errors common in range validations.

**Q: How is EP different from BVA?**
> A: Equivalence Partitioning groups inputs into partitions where all values behave the same—I test one representative value from each partition to reduce test count while maintaining coverage. BVA specifically focuses on boundary values within those partitions. EP answers "what groups exist?" while BVA answers "what are the edges?" I use both together: EP to identify partitions, BVA to test their boundaries.

---

## Bug Life Cycle

### What is Bug Life Cycle?

**Definition**: The journey of a bug from discovery to closure, including all status changes and activities.

### Standard Bug Life Cycle

```
    ┌─────────┐
    │   NEW   │ ← Tester finds and reports bug
    └────┬────┘
         │
         ▼
    ┌─────────┐
    │ASSIGNED │ ← Lead assigns to developer
    └────┬────┘
         │
         ▼
    ┌─────────┐
    │  OPEN   │ ← Developer starts working on it
    └────┬────┘
         │
         ├──────────────────┐
         ▼                  ▼
    ┌─────────┐       ┌───────────┐
    │  FIXED  │       │ REJECTED  │ ← Not a bug / Duplicate / Won't fix
    └────┬────┘       └───────────┘
         │
         ▼
    ┌─────────┐
    │ RETEST  │ ← Tester verifies the fix
    └────┬────┘
         │
         ├──────────────────┐
         ▼                  ▼
    ┌─────────┐       ┌──────────┐
    │VERIFIED │       │ REOPENED │ ← Fix didn't work
    └────┬────┘       └──────────┘
         │                  │
         ▼                  │
    ┌─────────┐             │
    │ CLOSED  │ ◄───────────┘
    └─────────┘
```

### Bug Statuses Explained

| Status | Who Sets | Meaning |
|--------|----------|---------|
| New | Tester | Bug just reported |
| Assigned | Lead/Manager | Bug assigned to specific developer |
| Open | Developer | Developer acknowledged and working |
| Fixed | Developer | Code fix completed |
| Retest | Tester | Tester is verifying the fix |
| Verified | Tester | Fix confirmed working |
| Closed | Tester/Lead | Bug is completely resolved |
| Reopened | Tester | Fix didn't work or bug returned |
| Rejected | Developer/Lead | Not a bug or won't be fixed |
| Deferred | Lead/PO | Will fix in future release |
| Duplicate | Lead | Already reported elsewhere |

### Real-Life Bug Journey

**Bug**: "Cart total doesn't include tax"

1. **NEW**: Tester reports bug with steps, screenshots
2. **ASSIGNED**: Lead assigns to Backend Developer
3. **OPEN**: Developer starts investigating
4. **FIXED**: Developer pushes tax calculation fix
5. **RETEST**: Tester tests on new build
6. **REOPENED**: Tax works but shipping tax is now missing
7. **OPEN**: Developer investigates again
8. **FIXED**: Complete fix for all tax calculations
9. **RETEST**: Tester verifies all tax scenarios
10. **VERIFIED**: All tests pass
11. **CLOSED**: Bug fully resolved

### Interview Q&A

**Q: Explain bug life cycle.**
> A: The bug life cycle tracks a bug from discovery to resolution. When I find a bug, I report it (New). A lead assigns it to a developer (Assigned). The developer works on it (Open) and fixes it (Fixed). I then retest (Retest). If the fix works, I mark it Verified, then Closed. If the fix fails, I Reopen it. Bugs can also be Rejected (not a bug), Deferred (fix later), or marked Duplicate.

---

## Severity vs Priority

### What is Severity?

**Definition**: The impact of a bug on the system/user. How bad is the bug?

**Set by**: Tester (technical assessment)

### Severity Levels

| Level | Meaning | Example |
|-------|---------|---------|
| **Blocker** | System unusable | App crashes on launch |
| **Critical** | Major function broken, no workaround | Payment always fails |
| **Major** | Major function broken, workaround exists | Can't login with Google, but email login works |
| **Minor** | Minor function affected | Sort by price shows wrong order |
| **Trivial** | Cosmetic issue | Button color slightly off |

### What is Priority?

**Definition**: How urgently the bug needs to be fixed. Business importance.

**Set by**: Product Owner/Manager (business decision)

### Priority Levels

| Level | Meaning | Timeframe |
|-------|---------|-----------|
| **P0** | Fix immediately | Within hours |
| **P1** | Fix in current sprint | Days |
| **P2** | Fix in next sprint | Weeks |
| **P3** | Fix when possible | Months |
| **P4** | Nice to have | Backlog |

### The Key Difference

| Aspect | Severity | Priority |
|--------|----------|----------|
| Question | How bad is it? | How soon to fix? |
| Perspective | Technical impact | Business importance |
| Set by | Tester | Product Owner |
| Based on | System impact | Business needs |

### Tricky Scenarios (Common Interview Topic!)

**High Severity, Low Priority**:
- Example: App crashes when user uploads 100+ images at once
- Severity: Critical (crash)
- Priority: Low (very few users do this)

**Low Severity, High Priority**:
- Example: Company logo is wrong on homepage
- Severity: Trivial (cosmetic)
- Priority: P0 (brand reputation, executives noticed)

**High Severity, High Priority**:
- Example: Checkout fails for all users
- Both critical impact AND urgent business need

**Low Severity, Low Priority**:
- Example: Help text has typo in advanced settings
- Minor issue, not urgent

### Interview Q&A

**Q: Difference between severity and priority?**
> A: Severity measures the technical impact—how badly the bug affects the system. Priority measures business urgency—how soon we need to fix it. A critical crash (high severity) affecting a rarely-used feature might have low priority. A spelling error on the homepage (low severity) might have high priority because it's visible to all users and affects brand image. As a tester, I assess severity; product owner sets priority based on business needs.

**Q: Give an example of high priority, low severity bug.**
> A: The company logo appearing incorrectly on the homepage. Technically it's just a cosmetic issue (low severity—doesn't break functionality). But since every user sees the homepage and it affects brand perception, especially before a major launch, the business would want it fixed immediately (high priority).

---

## Sample Bug Reports

### Bug Report 1: Critical Functional Bug

```
BUG ID: BUG-2024-001
TITLE: Payment fails with valid credit card showing "Transaction Declined"

SEVERITY: Critical
PRIORITY: P0

ENVIRONMENT:
- Application: E-commerce Web App v2.4.1
- Browser: Chrome 120.0, Firefox 121.0
- OS: Windows 11
- URL: https://staging.example.com

PRECONDITIONS:
- User is logged in
- Cart has items totaling $50
- Using test card: 4111-1111-1111-1111

STEPS TO REPRODUCE:
1. Navigate to cart page
2. Click "Proceed to Checkout"
3. Enter shipping address
4. Select "Credit Card" payment
5. Enter card details:
   - Number: 4111-1111-1111-1111
   - Expiry: 12/25
   - CVV: 123
6. Click "Pay Now"

EXPECTED RESULT:
Payment should process successfully. User should see "Order Confirmed" page.

ACTUAL RESULT:
Error message displayed: "Transaction Declined. Please try another payment method."
No order is created. Payment gateway logs show no transaction attempted.

EVIDENCE:
- Screenshot: [payment_error.png]
- Console logs: [console_log.txt]
- Network HAR: [network_capture.har]

ADDITIONAL INFO:
- Occurs on all browsers tested
- Started after build 2.4.1 deployment
- Previous build 2.4.0 works correctly
- Affects 100% of credit card payments

SUGGESTED INVESTIGATION:
Payment gateway API credentials may have changed or expired in new build.
```

### Bug Report 2: UI/Usability Bug

```
BUG ID: BUG-2024-002
TITLE: "Add to Cart" button not visible on mobile viewport

SEVERITY: Major
PRIORITY: P1

ENVIRONMENT:
- Application: E-commerce Web App v2.4.1
- Device: iPhone 14, Samsung Galaxy S23
- Browser: Safari, Chrome Mobile
- Screen: 390x844, 393x873

PRECONDITIONS:
- User is on any product detail page

STEPS TO REPRODUCE:
1. Open product page on mobile device (or use Chrome DevTools mobile emulation)
2. Scroll down to product details
3. Look for "Add to Cart" button

EXPECTED RESULT:
"Add to Cart" button should be visible and clickable on the screen.

ACTUAL RESULT:
Button is pushed below the fold and hidden behind the sticky footer.
Users cannot add items to cart on mobile without workaround.

WORKAROUND:
Rotate to landscape mode—button becomes visible.

EVIDENCE:
- Screenshot (Portrait): [mobile_portrait.png]
- Screenshot (Landscape): [mobile_landscape.png]
- Video: [mobile_cart_issue.mp4]

IMPACT:
Mobile users account for 65% of traffic. This blocks primary conversion action.
```

### Bug Report 3: Edge Case Bug

```
BUG ID: BUG-2024-003
TITLE: Applying 100% discount coupon results in $0.00 order blocking checkout

SEVERITY: Minor
PRIORITY: P2

ENVIRONMENT:
- Application: E-commerce Web App v2.4.1
- Browser: Chrome 120.0

PRECONDITIONS:
- Valid 100% discount coupon code: FREEBIE100
- Cart has items

STEPS TO REPRODUCE:
1. Add any item to cart
2. Go to checkout
3. Apply coupon code "FREEBIE100"
4. Cart total becomes $0.00
5. Click "Place Order"

EXPECTED RESULT:
Order should be placed (no payment needed for $0 order).

ACTUAL RESULT:
Error: "Payment required to complete order"
System requires payment even though total is $0.

EVIDENCE:
- Screenshot: [zero_order_error.png]

NOTES:
This is an edge case for promotional campaigns where 100% discounts are offered.
Similar flow works correctly for orders with payment.
```

---

## Complete Interview Q&A: Manual Testing

### Basic Questions

**Q: What is manual testing?**
> A: Manual testing is testing software by hand, without automation scripts. I execute test cases step by step, comparing actual results against expected results. It's essential for exploratory testing, usability evaluation, and situations where human judgment is needed.

**Q: What is a test case?**
> A: A test case is a set of conditions and steps to verify a specific functionality. It includes: Test ID, Title, Preconditions, Test Steps, Test Data, Expected Result, and Actual Result. A good test case is clear, repeatable, and traceable to requirements.

**Q: What makes a good test case?**
> A: A good test case is:
> - **Clear**: Anyone can understand and execute it
> - **Atomic**: Tests one thing only
> - **Traceable**: Links to a requirement
> - **Repeatable**: Same steps give same results
> - **Independent**: Doesn't depend on other tests
> - **Includes both positive and negative scenarios**

### Intermediate Questions

**Q: How do you decide what to test first?**
> A: I prioritize based on:
> 1. **Risk**: High-impact features first (payment, login)
> 2. **Frequency**: Commonly used features
> 3. **Recent changes**: Newly modified code
> 4. **Dependencies**: Core features that others depend on
> 5. **Deadline**: What's needed for upcoming release

**Q: How do you test a feature with incomplete requirements?**
> A: First, I document what's unclear and ask the product owner/BA for clarification. Meanwhile, I:
> - Study similar features in the app
> - Look at competitor products
> - Apply common sense and user perspective
> - Document my assumptions in test cases
> - Plan exploratory testing to discover expected behavior
> - Flag risks in the test plan

**Q: What do you do when you find a bug?**
> A: I:
> 1. **Reproduce** it to confirm it's consistent
> 2. **Isolate** it—find minimum steps to reproduce
> 3. **Document** with clear steps, screenshots/videos
> 4. **Verify** it's not a duplicate
> 5. **Report** in bug tracker with severity assessment
> 6. **Communicate** to team if it's blocking

### Scenario-Based Questions

**Q: You found a critical bug 2 hours before release. What do you do?**
> A: I immediately:
> 1. Inform the test lead and dev lead with bug details
> 2. Quickly verify reproduction steps and impact scope
> 3. Support the team in assessing whether to delay release or proceed with workaround
> 4. If fix is attempted, prioritize retesting that specific fix
> 5. Document everything for post-mortem
> 
> The decision to release isn't mine alone—I provide accurate information so stakeholders can decide.

**Q: How would you test a login page?**
> A: I'd cover these areas:
> 
> **Functional**:
> - Valid credentials → successful login
> - Invalid password → error message
> - Invalid email format → validation error
> - Empty fields → validation messages
> - Remember me functionality
> - Forgot password flow
> 
> **Security**:
> - SQL injection attempts blocked
> - Account lockout after failed attempts
> - Session management (timeout, concurrent sessions)
> - Password not visible by default
> - HTTPS enforced
> 
> **Usability**:
> - Clear error messages
> - Tab order correct
> - Enter key submits form
> 
> **Boundary**:
> - Password at min/max length
> - Email at max length
> - Special characters in inputs

---

## Quick Reference Card

```
┌──────────────────────────────────────────────────────────┐
│                 MANUAL TESTING CORE                      │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  BLACK-BOX: Test without code knowledge (user view)      │
│  WHITE-BOX: Test with code knowledge (developer view)    │
│                                                          │
│  FUNCTIONAL: Does feature work per requirements?         │
│  REGRESSION: Do existing features still work?            │
│                                                          │
│  SMOKE: Wide + Shallow = Build acceptance                │
│  SANITY: Narrow + Deep = Specific fix verification       │
│                                                          │
│  EXPLORATORY: Learn + Design + Execute simultaneously    │
│                                                          │
│  TEST DESIGN TECHNIQUES:                                 │
│  • BVA: Test at boundaries (min, min+1, max-1, max)      │
│  • EP: One test per partition (group of similar inputs)  │
│  • Decision Table: Test condition combinations           │
│                                                          │
│  BUG LIFECYCLE:                                          │
│  New → Assigned → Open → Fixed → Retest → Verified →     │
│  Closed (or Reopened)                                    │
│                                                          │
│  SEVERITY (Impact): Blocker > Critical > Major > Minor   │
│  PRIORITY (Urgency): P0 > P1 > P2 > P3 > P4              │
│                                                          │
│  High Severity ≠ High Priority                           │
│  (Logo error = Low severity, High priority)              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```
