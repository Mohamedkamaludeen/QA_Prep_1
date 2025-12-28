# 4️⃣ Agile & Scrum Basics

Most companies use Agile. Understanding it is essential for interviews.

---

## What is Agile?

### Definition

**Agile** is a mindset and approach to software development that emphasizes:
- Iterative, incremental delivery
- Flexibility to change
- Collaboration between team and customer
- Working software over documentation

**Analogy**: Instead of planning a 1-year road trip in detail upfront, Agile is like planning week by week, adjusting route based on weather, discoveries, and changing interests.

### Why Agile Exists

**Traditional (Waterfall) Problems**:
- Requirements gathered once, then development for months
- Customer sees product only at the end
- Changes are expensive and disruptive
- Testing happens late, bugs found late
- High risk of building the wrong thing

**Agile Solution**:
- Deliver working software in short cycles (1-4 weeks)
- Customer feedback continuously
- Embrace change even late in development
- Test early and often
- Lower risk through early validation

---

## Agile Principles (Manifesto)

### The 4 Values

```
┌─────────────────────────────────────────────────────────────────┐
│                     AGILE MANIFESTO VALUES                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Individuals and Interactions  >  Processes and Tools          │
│                                                                  │
│   Working Software              >  Comprehensive Documentation  │
│                                                                  │
│   Customer Collaboration        >  Contract Negotiation         │
│                                                                  │
│   Responding to Change          >  Following a Plan             │
│                                                                  │
│   (While items on right have value, we value items on left more)│
└─────────────────────────────────────────────────────────────────┘
```

### 12 Principles (Simplified)

1. **Satisfy customer** through early, continuous delivery
2. **Welcome change** even late in development
3. **Deliver frequently** (weeks, not months)
4. **Business and developers** work together daily
5. **Trust motivated people** and support them
6. **Face-to-face conversation** is most effective
7. **Working software** is the primary measure of progress
8. **Sustainable pace**—no crunch culture
9. **Technical excellence** and good design
10. **Simplicity**—maximize work not done
11. **Self-organizing teams** produce best results
12. **Reflect and adjust** regularly

---

## Scrum Framework

### What is Scrum?

**Scrum** is the most popular Agile framework. It provides structure through roles, events, and artifacts while maintaining Agile flexibility.

**Key Characteristics**:
- Fixed-length sprints (usually 2 weeks)
- Defined roles (PO, SM, Dev Team)
- Regular ceremonies (planning, daily, review, retro)
- Continuous improvement

---

## Scrum Roles

### 1. Product Owner (PO)

**Responsibilities**:
- Defines WHAT to build (product vision)
- Manages product backlog (prioritized list of features)
- Represents customer/stakeholders
- Accepts or rejects work results
- Makes decisions on scope

**Key for QA**: Work with PO to clarify acceptance criteria. PO decides if feature is "done."

### 2. Scrum Master (SM)

**Responsibilities**:
- Facilitates Scrum process
- Removes obstacles/blockers
- Coaches team on Agile practices
- Shields team from interruptions
- NOT a manager—a servant leader

**Key for QA**: SM helps resolve blockers like environment issues or unclear requirements.

### 3. Development Team

**Includes**: Developers, QA Engineers, Designers, etc.

**Responsibilities**:
- Delivers working software each sprint
- Self-organizing (decides HOW to build)
- Cross-functional (has all skills needed)
- Collectively responsible for quality

**Key for QA**: You're part of the dev team, not separate. Quality is everyone's responsibility.

### Role Comparison

| Aspect | Product Owner | Scrum Master | Dev Team |
|--------|---------------|--------------|----------|
| Focus | WHAT to build | HOW to work | HOW to build |
| Accountability | Product value | Process | Delivery |
| Decisions | Features, priority | Process | Technical |
| Represents | Business/Customer | Scrum principles | Execution |

---

## Scrum Ceremonies (Events)

### 1. Sprint Planning

**When**: Start of each sprint
**Duration**: 2-4 hours (for 2-week sprint)
**Attendees**: Entire Scrum team

**Purpose**:
- Select items from backlog for the sprint
- Define sprint goal
- Break items into tasks
- Commit to what can be delivered

**QA Activities**:
- Review acceptance criteria
- Estimate testing effort
- Identify test dependencies
- Flag risks early

**Output**: Sprint backlog (committed items + tasks)

### 2. Daily Scrum (Stand-up)

**When**: Every day, same time
**Duration**: 15 minutes maximum
**Attendees**: Dev team (PO/SM optional)

**Each Person Answers**:
1. What did I do yesterday?
2. What will I do today?
3. Any blockers?

**QA Example**:
> "Yesterday I completed testing for the login feature—found 2 bugs. Today I'll start testing the cart functionality. I'm blocked on test data for the payment module—need help from DevOps."

**Tips**:
- Stand up (keeps it short)
- Focus on sprint goal
- Take detailed discussions offline

### 3. Sprint Review (Demo)

**When**: End of sprint
**Duration**: 1-2 hours
**Attendees**: Scrum team + stakeholders

**Purpose**:
- Demo working software
- Get stakeholder feedback
- Discuss what was done vs. planned
- Adapt backlog based on feedback

**QA Activities**:
- Support demo with test results
- Present quality metrics
- Highlight risks or concerns
- Answer questions about testing

### 4. Sprint Retrospective (Retro)

**When**: After sprint review
**Duration**: 1-1.5 hours
**Attendees**: Scrum team only

**Purpose**:
- Reflect on the sprint
- Identify what went well
- Identify improvements
- Create action items

**Format Example**:
```
What went well?          What could improve?       Action items?
───────────────────────────────────────────────────────────────
• Good collaboration     • Late builds to test     • Automate deploy
• Quick bug fixes        • Unclear requirements    • Acceptance criteria
• Daily standups helped  • Flaky test environment  • template
                                                   • DevOps to fix env
```

**QA Topics to Raise**:
- Build quality issues
- Environment problems
- Documentation gaps
- Process improvements

### 5. Backlog Refinement (Grooming)

**When**: Mid-sprint (ongoing)
**Duration**: 1-2 hours per sprint
**Attendees**: PO + Dev team

**Purpose**:
- Clarify upcoming backlog items
- Add details and acceptance criteria
- Estimate effort
- Break large items into smaller ones

**QA Activities**:
- Ask clarifying questions
- Identify test scenarios early
- Flag testability concerns
- Estimate testing effort

---

## Sprint Life Cycle

### Visual Overview

```
┌─────────────────── SPRINT (2 weeks) ──────────────────┐
│                                                        │
│  Day 1          Days 2-9              Day 10          │
│  ┌──────┐       ┌──────────────────┐  ┌─────────────┐ │
│  │Sprint│       │                  │  │Sprint Review│ │
│  │Plan  │──────▶│ Development      │─▶│(Demo)       │ │
│  └──────┘       │ + Testing        │  └─────────────┘ │
│                 │ (Daily Standups) │         │        │
│                 └──────────────────┘         ▼        │
│                                       ┌─────────────┐ │
│                                       │Retrospective│ │
│                                       └─────────────┘ │
│                                                        │
│  Ongoing: Backlog Refinement (1-2 hours/week)         │
└────────────────────────────────────────────────────────┘
```

### Day-by-Day Breakdown (2-Week Sprint)

| Day | Development | QA Activities |
|-----|-------------|---------------|
| 1 | Sprint Planning | Clarify acceptance criteria, estimate testing |
| 2-3 | Start coding | Prepare test cases, set up test data |
| 4-5 | First features ready | Begin testing, log bugs early |
| 6-7 | Bug fixes + more features | Continue testing, regression checks |
| 8-9 | Final features + fixes | Complete testing, final regression |
| 10 | Code freeze | Final verification, prepare demo data |
| 11 | Demo + Retro | Present quality status, suggest improvements |

---

## Role of QA in Agile

### QA is Integrated, Not Separate

**Traditional**: Dev finishes → throws over wall → QA tests
**Agile**: QA works alongside developers throughout the sprint

### QA Responsibilities in Agile

#### 1. Sprint Planning
- Review and clarify acceptance criteria
- Estimate testing effort
- Identify risks and dependencies
- Ensure stories are testable

#### 2. During Sprint
- Write test cases as stories are developed
- Test features as they're completed (not all at end)
- Collaborate with developers on bugs
- Perform exploratory testing
- Update regression suite

#### 3. Definition of Done (DoD)
- Help define what "done" means
- Ensure quality criteria are included

**Example DoD**:
```
A story is DONE when:
✓ Code is written and reviewed
✓ Unit tests pass (80%+ coverage)
✓ Feature tested by QA
✓ No critical/major bugs open
✓ Documentation updated
✓ Accepted by Product Owner
```

#### 4. Continuous Improvement
- Participate in retrospectives
- Suggest process improvements
- Share testing metrics
- Advocate for quality practices

### Shift-Left Testing

**Concept**: Move testing earlier in the development process.

**Traditional**:
```
Requirements → Design → Development → ──────────Testing──────────
                                      (Testing happens late)
```

**Shift-Left**:
```
Requirements → Design → Development → Testing
    ↑            ↑           ↑           ↑
   Test        Test        Test        Test
  Review      Review      in Dev     Execution
```

**Benefits**:
- Find defects earlier (cheaper to fix)
- Clarify requirements through testing lens
- Better test coverage
- Faster feedback loops

### QA in Agile: Common Interview Scenarios

**Scenario 1**: "Development is delayed. Sprint has 3 days left and features aren't ready for testing."

**Good Answer**:
> I would:
> 1. Raise this in daily standup as a risk
> 2. Prioritize testing based on feature importance
> 3. Test completed features immediately, don't wait
> 4. Work with SM to see if scope can be reduced
> 5. Prepare test cases in parallel for features still in dev
> 6. Communicate realistic expectations to PO

**Scenario 2**: "Requirements changed mid-sprint."

**Good Answer**:
> I would:
> 1. Understand the change impact with PO
> 2. Update test cases affected by the change
> 3. Re-estimate testing effort
> 4. Communicate if this affects sprint commitment
> 5. In retro, discuss how to minimize mid-sprint changes

---

## Agile Interview Questions

### Basic Questions

**Q: What is Agile?**
> A: Agile is an iterative approach to software development that emphasizes flexibility, collaboration, and delivering working software in short cycles. Instead of one long development phase followed by testing, Agile delivers incrementally, getting customer feedback continuously. The Agile Manifesto values individuals, working software, customer collaboration, and responding to change.

**Q: What is Scrum?**
> A: Scrum is the most popular Agile framework. It structures work into fixed-length sprints (usually 2 weeks), defines roles (Product Owner, Scrum Master, Development Team), and uses ceremonies (planning, daily standup, review, retrospective) to ensure regular delivery and continuous improvement.

**Q: What is a sprint?**
> A: A sprint is a fixed time period (typically 2 weeks) during which the team commits to delivering a set of features. Each sprint starts with planning, includes daily standups, and ends with a review and retrospective. The goal is to have potentially shippable product at the end of each sprint.

### Role Questions

**Q: What is the role of QA in Agile?**
> A: In Agile, QA is integrated into the development team, not separate. I participate in sprint planning to clarify requirements and estimate testing. During the sprint, I test features as they're completed rather than waiting until the end. I collaborate closely with developers on bugs, participate in retrospectives to improve processes, and help define what "done" means for quality.

**Q: What is the difference between Product Owner and Scrum Master?**
> A: The Product Owner focuses on WHAT to build—they manage the product backlog, prioritize features, and represent customer needs. The Scrum Master focuses on HOW the team works—they facilitate Scrum practices, remove blockers, and coach the team. PO owns the product; SM owns the process.

### Ceremony Questions

**Q: What happens in sprint planning?**
> A: In sprint planning, the team:
> 1. Reviews the product backlog with the PO
> 2. Selects items they commit to completing
> 3. Defines a sprint goal
> 4. Breaks selected items into tasks
> 5. Estimates effort
> 
> As QA, I clarify acceptance criteria, estimate testing effort, and identify any test dependencies or risks.

**Q: What is the purpose of retrospective?**
> A: The retrospective is for continuous improvement. The team reflects on the sprint—what went well, what could improve, and creates action items. It's not about blame; it's about getting better. As QA, I might raise issues like late builds, unclear requirements, or suggest improvements like automation.

**Q: What do you say in daily standup?**
> A: I share three things briefly:
> 1. What I completed yesterday (tested login feature, found 2 bugs)
> 2. What I plan to do today (test cart feature, regression for login)
> 3. Any blockers (need test data for payment, environment is down)
> 
> I keep it under 2 minutes and take detailed discussions offline.

### Scenario Questions

**Q: How do you handle incomplete requirements in Agile?**
> A: In Agile, requirements evolve. I would:
> 1. Ask clarifying questions in backlog refinement
> 2. Work with PO to define clear acceptance criteria
> 3. Use exploratory testing to discover expected behavior
> 4. Document my assumptions in test cases
> 5. Test the most likely interpretations first
> 6. Flag ambiguities as risks in standup

**Q: What if you find a critical bug late in the sprint?**
> A: I would:
> 1. Immediately inform the team (dev lead, SM)
> 2. Provide clear reproduction steps and evidence
> 3. Help assess impact and severity
> 4. Support quick triage—can it be fixed before sprint end?
> 5. If not fixable, help decide: release without or extend?
> 6. In retro, discuss how to catch such bugs earlier

---

## Key Agile Terms for Interviews

| Term | Definition |
|------|------------|
| **Sprint** | Fixed time iteration (1-4 weeks) |
| **Backlog** | Prioritized list of work items |
| **User Story** | Feature from user perspective ("As a user, I want...") |
| **Acceptance Criteria** | Conditions that must be met for story to be "done" |
| **Velocity** | Amount of work team completes per sprint |
| **Burndown** | Chart showing remaining work vs. time |
| **Epic** | Large feature that spans multiple sprints |
| **Definition of Done** | Checklist that defines when work is complete |
| **Standup** | Daily 15-min sync meeting |
| **Timeboxing** | Fixed time for activity (prevents overrun) |

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                    AGILE & SCRUM BASICS                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  AGILE = Iterative, flexible, customer-focused development  │
│                                                             │
│  SCRUM ROLES:                                               │
│  • Product Owner: WHAT to build (backlog, priorities)       │
│  • Scrum Master: HOW to work (process, blockers)            │
│  • Dev Team: HOW to build (includes QA!)                    │
│                                                             │
│  SCRUM CEREMONIES:                                          │
│  • Sprint Planning: Select work, commit, plan               │
│  • Daily Standup: 15 min sync (done, doing, blockers)       │
│  • Sprint Review: Demo to stakeholders                      │
│  • Retrospective: What went well? Improve what?             │
│  • Refinement: Clarify upcoming backlog                     │
│                                                             │
│  SPRINT: 2-week cycle                                       │
│  Plan → Build/Test (daily standups) → Demo → Retro          │
│                                                             │
│  QA IN AGILE:                                               │
│  • Part of dev team, not separate                           │
│  • Test continuously, not at end                            │
│  • Shift-left: involve QA early                             │
│  • Collaborate, don't throw bugs over wall                  │
│                                                             │
│  DEFINITION OF DONE must include quality criteria!          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
