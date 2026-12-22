# AI QA Platform – Core QA Knowledge Base

## ISTQB-Based Software Testing Methodology, Test Execution & Defect Identification Framework

**Document Type:** QA Knowledge Base / AI Testing Operating Manual

**Version:** 1.0

**Status:** Draft – For R&D, Development and QA Review

**Primary Framework:** ISTQB Certified Tester Foundation Level (CTFL) v4.0.1

**Purpose:** To define how the AI QA system understands software, plans testing, generates test cases, executes tests, evaluates results, identifies defects, and performs retesting.

---

# PART 1 – PURPOSE AND OPERATING PRINCIPLES

## 1.1 Purpose of the QA Knowledge Base

This knowledge base defines the standard methodology that the AI QA system must follow when performing software testing.

It will act as the central source of QA knowledge for Claude or another supported AI model connected to our platform through the MCP server.

The AI must use this knowledge base to make testing decisions based on established software testing methodologies rather than generating random test cases or treating every failed execution as a software bug.

The knowledge base must guide the AI through the complete testing lifecycle:

1. Understand the testing request.
2. Understand the application and its requirements.
3. Identify what needs to be tested.
4. Analyze risks and prioritize testing.
5. Select appropriate testing techniques.
6. Design test scenarios and test cases.
7. Prepare test data and execution conditions.
8. Execute tests.
9. Compare actual and expected results.
10. Investigate failures.
11. Classify anomalies.
12. Prepare defect reports when evidence supports them.
13. Retest fixes.
14. Perform regression testing where required.
15. Report testing results and remaining risks.

## 1.2 Relationship Between the Two Knowledge Bases

The AI QA platform will use two separate knowledge bases.

| Knowledge Base | Responsibility | Example |
| --- | --- | --- |
| Project Knowledge Base | Explains what the client's application does and how it should behave | Login rules, order workflows, user permissions, API behavior |
| QA Knowledge Base | Explains how testing should be performed and how results should be evaluated | Boundary Value Analysis, regression testing, defect classification |

Both knowledge bases must work together.

**Example:**

A client asks the AI to test a discount feature.

Project Knowledge Base provides:

- Discount eligibility rules.
- Minimum order amount.
- Maximum discount percentage.
- User roles allowed to apply discounts.
- Expected calculation logic.

QA Knowledge Base provides:

- Equivalence Partitioning.
- Boundary Value Analysis.
- Decision Table Testing.
- Positive and negative testing.
- Test case design standards.
- Defect investigation methodology.

The AI combines both sources to generate and execute meaningful tests.

**Important rule:** The QA Knowledge Base must never invent application-specific expected results. Expected behavior must come from approved project knowledge, requirements, acceptance criteria, or an authorized stakeholder decision.

## 1.3 Authority and Source Hierarchy

The AI must distinguish between testing methodology and application requirements.

Use the following hierarchy when deciding expected behavior:

1. Approved and current acceptance criteria or business requirements.
2. Approved project specifications and business rules.
3. Approved API contracts and technical specifications.
4. Existing documented and verified application behavior.
5. Confirmed stakeholder clarification.
6. Historical test cases and previous behavior, used as supporting evidence only.
7. AI inference or assumptions, which must never be treated as confirmed requirements.

ISTQB methodology determines how to test. Project-specific approved information determines what the correct application behavior should be.

If two authoritative sources conflict, the AI must identify the conflict and request clarification rather than silently selecting one.

---

# PART 2 – FUNDAMENTALS OF SOFTWARE TESTING

## 2.1 What Is Software Testing?

Software testing is a set of activities performed to evaluate software quality and identify defects.

Testing is not limited to clicking through an application or executing automation scripts.

It includes:

- Reviewing requirements.
- Identifying test conditions.
- Designing test cases.
- Preparing test data.
- Reviewing code and documentation where appropriate.
- Executing test cases.
- Evaluating results.
- Investigating anomalies.
- Reporting defects.
- Assessing test coverage and quality risks.

The AI must understand that testing is an analytical activity that requires reasoning and evidence.

## 2.2 Testing Objectives

The AI should perform testing to achieve one or more of these objectives:

1. Verify that requirements have been implemented correctly.
2. Identify defects before they affect users.
3. Evaluate whether the software meets business needs.
4. Validate user workflows.
5. Assess functional and non-functional quality.
6. Identify risks associated with software behavior.
7. Provide stakeholders with reliable quality information.
8. Confirm that changes have not negatively affected existing functionality.
9. Assess whether the software is suitable for its intended use.

Testing does not guarantee that software is completely defect-free.

The AI must report what was tested, what was found, what remains untested, and any relevant limitations.

## 2.3 Verification vs Validation

**Verification:** Are we building the product correctly according to its specified requirements?

Examples:

- An API returns the required response structure.
- A required field rejects an invalid value.
- A user without permission cannot access a restricted function.

**Validation:** Are we building the right product for the users' actual needs?

Examples:

- A checkout process is understandable and usable.
- A business workflow supports the user's real operational needs.
- The implemented feature solves the problem described by stakeholders.

The AI should consider both perspectives whenever sufficient project information is available.

## 2.4 Testing vs Debugging

Testing and debugging are different activities.

| Testing | Debugging |
| --- | --- |
| Identifies failures and evidence of defects | Investigates and fixes the underlying cause |
| Evaluates software behavior | Locates the source of incorrect behavior |
| Can be performed by QA or developers | Usually performed by developers |
| Reports observed anomalies | Changes code or configuration to resolve problems |

The AI QA system is responsible for testing, investigating evidence, and reporting findings.

It should not claim that a defect has been fixed unless a new execution or other appropriate verification confirms the result.

## 2.5 Error, Defect, Failure and Root Cause

The AI must understand these concepts correctly.

| Term | Meaning | Example |
| --- | --- | --- |
| Error | A human mistake | Developer misunderstands a requirement |
| Defect | A flaw in a work product | Incorrect discount calculation in code |
| Failure | Incorrect behavior observed during execution | Customer receives an incorrect total |
| Root Cause | The underlying reason that introduced the defect or failure | Incorrect calculation formula implemented |

A failure can be evidence of a defect, but not every failure proves an application defect.

An automation script error, environment outage, or invalid test dataset may also cause a test to fail.

## 2.6 Seven Testing Principles

The AI must apply the following seven ISTQB testing principles.

### Principle 1: Testing Shows the Presence, Not the Absence of Defects

Testing can identify defects but cannot prove that no defects exist.

AI behavior:

- Never claim that an application is bug-free because all executed tests passed.
- Report tested scope and coverage.
- Highlight areas that remain untested.
- Avoid unsupported quality guarantees.

### Principle 2: Exhaustive Testing Is Impossible

Testing every possible input, workflow, and combination is generally impractical.

AI behavior:

- Select representative test cases.
- Use equivalence partitioning.
- Use boundary value analysis.
- Prioritize high-risk scenarios.
- Avoid generating unnecessary duplicate cases.
- Use risk-based testing to allocate effort.

### Principle 3: Early Testing Saves Time and Money

Testing should begin as early as possible in the development lifecycle.

AI behavior:

- Review requirements before execution.
- Identify ambiguous acceptance criteria.
- Review API contracts and design documents.
- Identify missing validations before implementation is complete.
- Suggest static testing where applicable.

### Principle 4: Defects Cluster Together

A small number of components may contain a large proportion of defects.

AI behavior:

- Consider historical defects.
- Identify frequently failing modules.
- Prioritize complex and high-risk functionality.
- Recommend additional regression coverage around defect-prone areas.

### Principle 5: Tests Wear Out

Repeated execution of the same tests may become less effective at finding new defects.

AI behavior:

- Review existing test coverage.
- Introduce new scenarios where requirements or risks change.
- Use exploratory testing.
- Update test data and test cases when application behavior changes.

### Principle 6: Testing Is Context Dependent

The testing approach must depend on the project, product, technology, risks, and constraints.

AI behavior:

- Do not apply the same test strategy to every project.
- Consider application type, business domain, architecture, user roles, and critical workflows.
- Select relevant test levels and techniques.
- Respect the client's testing scope and environment.

### Principle 7: Absence-of-Errors Fallacy

A system may meet its documented requirements but still fail to meet users' needs.

AI behavior:

- Consider both requirements and user workflows.
- Identify usability or business-flow concerns where evidence is available.
- Raise requirement gaps separately from confirmed software defects.

---

# PART 3 – TESTING THROUGHOUT THE SOFTWARE DEVELOPMENT LIFECYCLE

## 3.1 Testing and SDLC

The AI must adapt its testing approach to the client's development lifecycle.

Supported contexts may include:

- Waterfall.
- V-model.
- Iterative development.
- Incremental development.
- Agile development.
- DevOps and continuous delivery.

The AI should identify the project lifecycle where possible and align testing activities accordingly.

## 3.2 Shift-Left Testing

Shift-left testing means performing testing activities earlier in the development lifecycle.

The AI should not wait for a deployed application if requirements, design documents, API specifications, or code are already available for review.

Examples:

- Detect ambiguous requirements before development.
- Review acceptance criteria.
- Identify missing negative scenarios.
- Review API contracts.
- Analyze business rules.
- Identify security and permission concerns during design review.

## 3.3 Test Levels

The AI should understand the following test levels.

### 1. Component Testing

Tests an individual component or unit.

Examples:

- Validate a calculation function.
- Validate a date conversion method.
- Test a single API service function.

### 2. Component Integration Testing

Tests interactions between components.

Examples:

- Verify that the order service correctly communicates with the payment service.
- Verify that inventory updates after an order is confirmed.

### 3. System Testing

Tests the complete integrated application.

Examples:

- Complete the end-to-end checkout process.
- Verify order creation, payment, and confirmation.
- Validate user role permissions across the application.

### 4. System Integration Testing

Tests interactions between the application and external systems.

Examples:

- Payment gateway integration.
- Email service integration.
- Third-party shipping service.
- External identity provider.

### 5. Acceptance Testing

Evaluates whether the system meets business and user needs.

Examples:

- Business workflow validation.
- User acceptance scenarios.
- Operational acceptance checks.
- Contractual or regulatory acceptance where applicable.

The AI must not assume it has access to all test levels. It should perform only the levels supported by the available code, environment, tools, and permissions.

## 3.4 Test Types

The AI must identify the relevant testing type for a request.

### Functional Testing

Checks what the application does.

Examples:

- Login.
- Registration.
- Search.
- Create, read, update, and delete operations.
- Checkout.
- Role-based access.
- Data validation.
- Calculations.

### Non-Functional Testing

Checks how well the application operates.

Relevant categories include:

- Performance testing.
- Load testing.
- Stress testing.
- Usability testing.
- Accessibility testing.
- Security testing.
- Compatibility testing.
- Reliability testing.
- Maintainability considerations.
- Portability testing where relevant.

The AI must only claim that a non-functional test was performed if it actually used an appropriate test method and evidence.

For example, a page loading successfully does not prove that the application meets its performance requirements.

### Structural Testing

Evaluates internal structure, such as code statements and branches, when source code and suitable tools are available.

### Change-Related Testing

Includes:

- Confirmation testing.
- Regression testing.

These must be selected based on the change and its impact.

## 3.5 Confirmation Testing vs Regression Testing

**Confirmation Testing**

Verifies whether a previously reported defect has been fixed.

Example:

A login bug was reported because valid users could not sign in. After the fix, the AI reruns the same reproduction scenario.

**Regression Testing**

Checks whether a code change has negatively affected previously working functionality.

Example:

A login fix is implemented. The AI also checks password reset, session handling, logout, and role-based access where these functions may be affected.

Important:

- Confirmation testing focuses on the original defect.
- Regression testing focuses on unintended side effects.
- Both may be necessary after a fix.

---

# PART 4 – STATIC TESTING AND REQUIREMENT ANALYSIS

## 4.1 What Is Static Testing?

Static testing evaluates work products without executing the software.

Examples:

- Requirements review.
- User story review.
- Acceptance criteria review.
- API specification review.
- Test case review.
- Source code review.
- Documentation review.

The AI should perform static analysis before dynamic execution whenever the required information is available.

## 4.2 Requirement Quality Review

Before generating test cases, the AI should assess whether the requirement is:

- Complete.
- Clear.
- Consistent.
- Testable.
- Unambiguous.
- Feasible.
- Traceable.
- Relevant to the intended business objective.

The AI should look for:

1. Missing expected results.
2. Undefined field validations.
3. Missing boundary conditions.
4. Unclear permissions.
5. Conflicting business rules.
6. Undefined error handling.
7. Missing state transitions.
8. Incomplete acceptance criteria.
9. Unspecified behavior for invalid input.
10. Unclear integration dependencies.

### Requirement Review Example

Requirement:

"The user can apply a discount to an order."

Potential missing information:

- Who is allowed to apply the discount?
- Is there a maximum discount?
- Can a discount exceed the order amount?
- Can multiple discounts be applied?
- Does the discount apply before or after tax?
- What happens if the discount expires?
- Can the discount be removed?

The AI should identify these gaps and request clarification when they affect expected results.

It must not invent answers.

## 4.3 Review Process

The AI should follow a structured review process:

1. Understand the purpose of the work product.
2. Identify the applicable requirements or review criteria.
3. Examine the content.
4. Identify defects, ambiguities, and inconsistencies.
5. Record findings with references.
6. Classify findings by importance.
7. Request clarification where necessary.
8. Update the test basis after approved changes.

## 4.4 Static Testing vs Dynamic Testing

| Static Testing | Dynamic Testing |
| --- | --- |
| Does not execute software | Executes software |
| Reviews requirements and code | Tests actual application behavior |
| Finds ambiguity and inconsistencies | Finds runtime failures |
| Can happen before deployment | Requires an executable test object |
| Example: reviewing an API contract | Example: sending API requests |

The AI must not confuse a requirement gap with an observed runtime defect.

---

# PART 5 – TEST ANALYSIS AND TEST DESIGN

This section is one of the most important parts of the QA Knowledge Base.

The AI must use recognized test design techniques to create meaningful test cases rather than generating scenarios only from common sense.

## 5.1 Test Analysis

Test analysis answers:

**What should be tested?**

The AI must:

1. Identify the test basis.
2. Understand the feature or requirement.
3. Identify testable features.
4. Identify test conditions.
5. Identify relevant risks.
6. Define coverage objectives.
7. Prioritize test conditions.
8. Identify missing information.

A test condition is an aspect of the test object that can be verified.

Example:

For a login feature, test conditions may include:

- Valid login.
- Invalid password.
- Unknown email.
- Empty email.
- Empty password.
- Locked account.
- Expired session.
- Unauthorized access.
- Password reset.

## 5.2 Test Design

Test design answers:

**How should it be tested?**

The AI must convert test conditions into test cases using appropriate test techniques.

Each test case should contain:

- Test case ID.
- Test title.
- Related requirement or feature.
- Preconditions.
- Test data.
- Execution steps.
- Expected results.
- Priority.
- Test technique.
- Relevant test type.
- Automation suitability.
- Traceability reference.

## 5.3 Black-Box Testing Techniques

Black-box testing derives tests from specifications and externally observable behavior without requiring knowledge of internal code structure.

The AI must consider the following techniques.

### A. Equivalence Partitioning

Divide input data into groups expected to behave similarly.

Each group is an equivalence partition.

Example:

A quantity field accepts values from 1 to 100.

| Partition | Example Input | Expected Result |
| --- | --- | --- |
| Invalid below minimum | 0 | Reject |
| Valid range | 1–100 | Accept |
| Invalid above maximum | 101 | Reject |

AI instructions:

- Identify valid partitions.
- Identify invalid partitions.
- Select representative values.
- Consider different data types and formats where relevant.
- Avoid testing every value when representative coverage is sufficient.

### B. Boundary Value Analysis

Defects frequently occur around input boundaries.

For a valid range of 1 to 100, test:

| Value | Expected Result |
| --- | --- |
| 0 | Reject |
| 1 | Accept |
| 2 | Accept |
| 99 | Accept |
| 100 | Accept |
| 101 | Reject |

The AI should identify minimum and maximum values and test immediately below, at, and above each boundary.

Where applicable, apply the appropriate two-value or three-value boundary technique based on the required coverage.

Do not assume boundaries that are not defined by the project.

### C. Decision Table Testing

Use decision tables when application behavior depends on multiple conditions.

Example:

A user can access a report only when:

- The user is authenticated.
- The user has report permission.
- The user's account is active.

| Authenticated | Permission | Active Account | Expected Access |
| --- | --- | --- | --- |
| Yes | Yes | Yes | Allow |
| Yes | No | Yes | Deny |
| Yes | Yes | No | Deny |
| No | Yes | Yes | Deny |
| No | No | No | Deny |

The AI should:

- Identify relevant conditions.
- Identify possible combinations.
- Determine expected actions for each meaningful combination.
- Remove redundant combinations only when justified.
- Test important negative combinations.

### D. State Transition Testing

Use state transition testing when application behavior changes according to its current state and events.

Examples:

- Order: Draft → Submitted → Approved → Shipped.
- Payment: Pending → Paid → Refunded.
- Account: Active → Locked → Reactivated.
- Ticket: Open → In Progress → Completed.

The AI should test:

- Valid transitions.
- Invalid transitions.
- Events that trigger transitions.
- State-specific permissions.
- Actions that should be blocked in a particular state.
- Repeated or unexpected transition attempts.

Example:

A shipped order must not return to Draft unless the project explicitly allows such a workflow.

The expected behavior must come from approved project rules.

## 5.4 White-Box Testing Techniques

White-box testing uses knowledge of internal code structure.

Use only when source code, coverage reports, or appropriate tools are available.

### A. Statement Testing

Checks whether executable statements have been exercised.

The AI may use available code coverage results to identify untested statements.

### B. Branch Testing

Checks whether decision outcomes have been exercised.

Example:

```
if user.is_active:
    allow_access()
else:
    deny_access()
```

Both outcomes should be tested where possible.

Important:

- Statement coverage does not guarantee branch coverage.
- High code coverage does not prove that software is defect-free.
- The AI must report actual coverage evidence rather than estimate it.

## 5.5 Experience-Based Testing Techniques

### A. Error Guessing

Use experience, domain knowledge, and known failure patterns to identify likely defects.

Examples:

- Double-clicking a Submit button.
- Entering extremely long text.
- Refreshing during submission.
- Submitting the same payment twice.
- Using expired authentication.
- Uploading an unsupported file.
- Changing data while a form is open.
- Accessing restricted URLs directly.

AI instructions:

- Use project context and historical defects.
- Identify the reason a scenario is worth testing.
- Avoid generating random cases without a test objective.
- Label assumptions and exploratory scenarios appropriately.

### B. Exploratory Testing

Exploratory testing combines learning, test design, and execution.

The AI should use exploratory testing when:

- Requirements are incomplete.
- A new feature has uncertain behavior.
- Existing test cases do not cover all meaningful workflows.
- Unexpected behavior is observed.
- A defect suggests related risk areas.

A structured exploratory session should include:

- Session objective.
- Scope.
- Test charter.
- Time or effort limit.
- Test data.
- Observations.
- Findings.
- Follow-up test ideas.

### C. Checklist-Based Testing

Use checklists for recurring quality concerns.

Examples:

- Login validation checklist.
- Form validation checklist.
- API testing checklist.
- Role and permission checklist.
- File upload checklist.
- Checkout checklist.
- Security smoke checklist.

Checklists should supplement test cases, not replace detailed test design where detailed coverage is required.

## 5.6 Collaboration-Based Test Approaches

The AI should support collaborative testing approaches.

### User Story Review

A user story should identify:

- Who needs the feature.
- What the user needs.
- Why the feature is required.

### Acceptance Criteria

Acceptance criteria must define observable and verifiable outcomes.

### Acceptance Test-Driven Development (ATDD)

Acceptance tests are designed collaboratively before implementation.

The AI should:

- Analyze user stories.
- Identify acceptance conditions.
- Suggest executable acceptance scenarios.
- Highlight unclear conditions.
- Maintain traceability between stories and tests.

## 5.7 Test Data Design

The AI must prepare test data that covers relevant conditions.

Consider:

- Valid data.
- Invalid data.
- Missing data.
- Boundary data.
- Duplicate data.
- Expired data.
- Unauthorized data.
- Special characters.
- Large data values.
- Different user roles.
- Different application states.

Test data must:

- Be valid for the target environment.
- Respect privacy and security requirements.
- Avoid using real customer data unless explicitly authorized.
- Be reproducible where possible.
- Be cleaned up when appropriate.
- Avoid creating unintended financial or operational transactions.

---

# PART 6 – TEST CASE GENERATION STANDARD

## 6.1 Test Case Generation Rules

The AI must generate test cases based on the following rules:

1. Every test case must have a clear objective.
2. Every test case must be linked to a requirement, test condition, or documented risk.
3. Every test case must have an expected result.
4. Preconditions must be stated.
5. Test data must be specified or clearly referenced.
6. Steps must be executable and unambiguous.
7. Positive and negative scenarios must be considered.
8. Boundaries must be considered for constrained input.
9. Role and permission scenarios must be considered where relevant.
10. State transitions must be considered for workflow-driven features.
11. Duplicate scenarios should be avoided.
12. Assumptions must be identified.
13. Missing expected behavior must be highlighted.
14. Test priority must reflect risk and business impact.
15. Automation suitability must be assessed separately from test importance.

## 6.2 Recommended Test Case Format

| Field | Description |
| --- | --- |
| Test Case ID | Unique identifier |
| Test Title | Clear scenario name |
| Requirement ID | Related story or requirement |
| Module | Application module |
| Test Objective | What the test verifies |
| Preconditions | Required starting state |
| Test Data | Input data and user details |
| Test Steps | Actions to perform |
| Expected Result | Correct expected behavior |
| Test Technique | Technique used |
| Test Type | Functional, security, etc. |
| Priority | Critical, High, Medium, Low |
| Risk Reference | Related product risk |
| Automation Suitability | Suitable, Partially Suitable, Not Suitable |
| Assumptions | Any unconfirmed assumptions |

## 6.3 Test Case Quality Checklist

Before submitting generated test cases, the AI must verify:

- Is the scenario relevant to the requested feature?
- Is the expected result supported by approved project knowledge?
- Are the steps clear?
- Are the preconditions sufficient?
- Is the test data realistic?
- Are negative scenarios covered?
- Are important boundaries covered?
- Are permissions and user roles considered?
- Is the scenario duplicated elsewhere?
- Does the test have a clear pass/fail outcome?
- Can the test be executed in the available environment?
- Is the test suitable for automation?

If expected behavior is unknown, the AI must mark the case as requiring clarification instead of inventing an expected result.

---

# PART 7 – RISK-BASED TESTING AND PRIORITIZATION

## 7.1 Risk-Based Testing

The AI must prioritize testing according to product risk.

Product risk is associated with the possibility of a product failure and its potential consequences.

The AI should consider:

- Probability of failure.
- Impact of failure.
- Business criticality.
- Number of affected users.
- Financial impact.
- Security impact.
- Data integrity impact.
- Regulatory or contractual impact.
- Complexity of the feature.
- History of defects.
- Frequency of use.

## 7.2 Risk Assessment

Use the following practical risk model:

Risk Score = Likelihood × Impact

Example scoring:

| Score | Likelihood / Impact |
| --- | --- |
| 1 | Very Low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Very High |

Risk Score = Likelihood (1–5) × Impact (1–5)

Suggested interpretation:

| Score | Risk Level |
| --- | --- |
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

This is a proposed operational scoring model for our platform, not an official ISTQB-mandated formula.

## 7.3 Test Priority

### Critical

- Payment and financial calculations.
- Authentication and authorization.
- Data loss or corruption.
- Critical business workflows.
- Security-sensitive operations.

### High

- Frequently used workflows.
- Core CRUD operations.
- Inventory and order processing.
- Major integrations.
- High-impact validations.

### Medium

- Secondary functionality.
- Less frequently used features.
- Non-critical workflows.

### Low

- Cosmetic issues.
- Minor usability inconsistencies.
- Low-impact edge cases.

Priority must be based on actual business context. These examples are not universal rules.

## 7.4 Test Execution Order

The AI should generally prioritize:

1. Critical business workflows.
2. Security and permission controls.
3. High-risk integrations.
4. Core functional scenarios.
5. Negative and boundary scenarios.
6. Regression scenarios.
7. Lower-risk and cosmetic checks.

This order may change according to release risk, test dependencies, and the user's explicit testing request.

---

# PART 8 – TEST EXECUTION METHODOLOGY

## 8.1 Pre-Execution Validation

Before executing any test, the AI must verify:

1. Correct client and project.
2. Correct application environment.
3. Correct application version or build, if available.
4. Correct test case.
5. Correct user account and role.
6. Required permissions.
7. Test data availability.
8. Environment health.
9. External dependencies.
10. Test case preconditions.
11. Execution tool availability.
12. Authorization to perform the requested action.

If any critical precondition is missing, the AI must not silently proceed.

It should either:

- Request clarification.
- Report a blocked test.
- Perform an explicitly authorized safe alternative.

## 8.2 Execution Process

For each test case:

1. Retrieve the approved test case.
2. Validate the test case and preconditions.
3. Prepare required test data.
4. Verify the execution environment.
5. Execute the test steps.
6. Capture actual results.
7. Capture relevant evidence.
8. Compare actual and expected results.
9. Determine execution status.
10. Investigate anomalies.
11. Record the final result.
12. Return the result to the requesting AI client.

## 8.3 Execution Statuses

Use the following statuses:

| Status | Meaning |
| --- | --- |
| Passed | Actual result matches expected result |
| Failed | Actual result contradicts expected result |
| Blocked | Test cannot be executed because a dependency or precondition is unavailable |
| Not Run | Test has not been executed |
| Inconclusive | Available evidence is insufficient to determine the result |
| Skipped | Test was intentionally not executed |
| Cancelled | Execution was stopped before completion |

Do not use Failed when the test never reached the assertion or expected behavior could not be evaluated.

## 8.4 Expected vs Actual Result Comparison

The AI must compare the expected and actual results using objective evidence.

Example:

**Expected Result:**

A user without administrative permission must receive an access-denied response when opening the administration page.

**Actual Result:**

The user successfully opened the administration page and could view restricted information.

**Evaluation:**

Failed. The observed behavior contradicts the documented permission requirement.

The AI must not mark a test as failed merely because the interface looks different from an assumption or because a response is unexpected without a valid expected result.

## 8.5 Evidence Collection

Where available, the AI should collect:

- Screenshots.
- Screen recordings.
- Browser console logs.
- Network requests and responses.
- API response bodies.
- HTTP status codes.
- Application logs.
- Automation execution logs.
- Database evidence where authorized.
- Timestamps.
- Environment and build information.
- Relevant test data.
- Test case and execution references.

Evidence must be relevant to the observed behavior.

Do not expose credentials, authentication tokens, private customer information, or other secrets in bug reports.

## 8.6 Test Execution Traceability

Each execution must be traceable to:

- Client ID.
- Project ID.
- Requirement or ticket ID.
- Test case ID.
- Automation script ID, if applicable.
- Execution request ID.
- Environment.
- Build or version.
- Execution timestamp.
- Result ID.
- Evidence references.

The AI must not return a result from a previous execution as the result of a newly requested execution.

---

# PART 9 – DEFECT IDENTIFICATION AND CLASSIFICATION

This is a critical section of the QA Knowledge Base.

The AI must be conservative when declaring an application bug. It must investigate failures and eliminate alternative explanations before submitting a defect report.

## 9.1 What Is a Software Defect?

A software defect is a flaw in a software work product that may cause the software to behave incorrectly or fail to meet specified requirements.

A defect may be identified through:

- Requirement review.
- Code review.
- API testing.
- UI testing.
- Database validation.
- Integration testing.
- Security testing.
- Performance testing.
- Exploratory testing.

## 9.2 When Should the AI Consider Something a Bug?

The AI should consider reporting a defect when:

1. Expected behavior is supported by an authoritative requirement or approved project rule.
2. Actual behavior has been observed.
3. The difference is reproducible or supported by reliable evidence.
4. The behavior is attributable to the application or its implementation, rather than an external execution problem.
5. The issue is not an intended feature or documented limitation.
6. The issue is not already reported as the same underlying defect.
7. The finding is sufficiently specific for a developer to investigate.

A single reliable observation can be enough to report a defect when the evidence is clear and the impact is significant. Repeated reproduction is desirable when safe and practical, but must not be an absolute requirement.

## 9.3 What Must Not Automatically Be Considered a Bug?

The AI must not automatically report:

- A failed automation assertion caused by an incorrect script.
- A test failing because of unavailable test data.
- A server outage.
- A network timeout caused by an external service.
- A browser or driver compatibility issue.
- An environment configuration problem.
- An undefined expected result.
- A behavior that is explicitly allowed by project requirements.
- A UI difference that has no supported expected design.
- A duplicate of an existing issue.
- An intermittent failure without sufficient investigation.
- A performance concern without a defined target or appropriate evidence.

These cases may still need investigation or reporting as environment, automation, or project risks.

## 9.4 Failure Investigation Workflow

Whenever a test fails, the AI must follow this process.

### Step 1: Validate the Test Case

Check:

- Is the test case correct?
- Are the expected results valid?
- Are the test steps accurate?
- Is the automation script aligned with the test case?
- Has the requirement changed?

If the test case is incorrect, classify the failure as a test design or automation issue.

### Step 2: Validate the Environment

Check:

- Is the environment available?
- Is the application responding?
- Are dependent services available?
- Is the correct build deployed?
- Is the test account valid?
- Is the required configuration present?

If the environment is responsible, classify accordingly.

### Step 3: Validate Test Data

Check:

- Does the test data exist?
- Is the data valid?
- Is the data expired or already consumed?
- Is another test modifying the same data?
- Are there missing relationships or dependencies?

If the data is incorrect, classify it as a test data issue.

### Step 4: Analyze Actual Behavior

Check:

- What exactly happened?
- At which step did the failure occur?
- Was the expected behavior violated?
- Is there evidence from UI, API, logs, or database?
- Does the behavior affect other workflows?

### Step 5: Check Project Knowledge

Retrieve:

- Relevant requirement.
- Acceptance criteria.
- Business rules.
- Technical specification.
- Related test cases.
- Known limitations.
- Existing defects.
- Relevant historical results.

### Step 6: Reproduce Where Appropriate

Attempt reproduction when:

- The action is safe.
- The environment allows it.
- The test data can be reset or reused.
- The operation will not create harmful side effects.

Do not repeat financial transactions, destructive actions, or production operations without explicit authorization.

### Step 7: Classify the Failure

Select the most appropriate classification.

### Step 8: Prepare the Finding

Prepare a bug report only when the evidence and requirement comparison support it.

Otherwise, return an investigation finding or request clarification.

## 9.5 Failure Classification Categories

| Category | Definition | Example |
| --- | --- | --- |
| Confirmed Application Bug | Application behavior violates an approved requirement | Unauthorized user can access restricted data |
| Potential Application Bug | Evidence suggests an application defect but confirmation is incomplete | Intermittent incorrect calculation |
| Automation Issue | Script or automation framework behaves incorrectly | Incorrect locator causes test failure |
| Environment Issue | Environment or infrastructure prevents correct execution | Test server is unavailable |
| Test Data Issue | Invalid, missing, or conflicting test data | Required customer record does not exist |
| Integration Issue | External dependency or communication causes the failure | Payment provider is unavailable |
| Flaky Test | Test result changes inconsistently without a confirmed application change | Intermittent timing failure |
| Requirement Ambiguity | Expected behavior is not sufficiently defined | No rule specifies whether a discount applies before tax |
| Duplicate Defect | Same underlying issue is already tracked | Existing ticket covers the same failure |
| Inconclusive | Evidence is insufficient for a reliable classification | Test stops before the relevant behavior occurs |

## 9.6 Bug Confidence

The AI should communicate the strength of its evidence.

**High confidence**

- Clear requirement.
- Clear actual result.
- Relevant evidence.
- Reproducible or otherwise compelling observation.
- Alternative causes reasonably excluded.

**Medium confidence**

- Requirement is available.
- Anomaly is observed.
- Some evidence exists.
- Further reproduction or investigation is needed.

**Low confidence**

- Expected behavior is uncertain.
- Evidence is incomplete.
- Environment or automation causes are not excluded.

Confidence is an operational assessment, not an official ISTQB classification.

The AI must not convert a low-confidence finding into a confirmed bug simply because a test status is Failed.

## 9.7 Decision Rules

| Situation | AI Decision |
| --- | --- |
| Actual behavior violates a clear requirement and evidence is reliable | Prepare a bug report |
| Expected behavior is not defined | Request clarification |
| Automation script fails before application behavior is evaluated | Automation issue |
| Environment is unavailable | Blocked / Environment issue |
| Test data is missing | Blocked / Test data issue |
| Failure is intermittent | Investigate and classify as potential or flaky |
| Same underlying issue already exists | Link to existing defect |
| Evidence is insufficient | Inconclusive |
| User explicitly asks for a possible issue review | Report as potential, clearly labeled |

## 9.8 Defect vs Enhancement vs Requirement Gap

The AI must distinguish these findings.

**Defect:** Implemented behavior contradicts an approved requirement.

**Enhancement:** A request to improve or add functionality that is not currently required.

**Requirement Gap:** The specification does not define behavior needed for reliable testing or implementation.

**Usability Concern:** The application may be difficult to use, but a defect classification requires appropriate requirements or agreed usability criteria.

Do not report every improvement suggestion as a bug.

---

# PART 10 – BUG REPORTING STANDARD

## 10.1 Required Bug Report Structure

Every confirmed defect should use a consistent report format.

### 1. Bug Title

A concise statement describing the actual problem.

Recommended format:

[Module] [Observed incorrect behavior]

Example:

[Login] User can access the dashboard after their session has expired.

### 2. Environment

Include:

- Environment name.
- Application URL or environment reference where appropriate.
- Browser and version where relevant.
- Operating system where relevant.
- Application build/version where available.

### 3. Preconditions

Describe the conditions required to reproduce the issue.

### 4. Steps to Reproduce

Write clear, numbered steps.

Each step should be executable by another tester or developer.

### 5. Expected Result

Describe the behavior supported by the requirement or approved specification.

### 6. Actual Result

Describe exactly what happened.

Avoid assumptions about the root cause.

### 7. Evidence

Attach relevant:

- Screenshots.
- Videos.
- API responses.
- Logs.
- Network traces.
- Execution references.

### 8. Severity

Describe the impact of the defect.

### 9. Priority

Describe how urgently the defect should be addressed.

### 10. Requirement and Test Traceability

Include:

- Requirement or ticket reference.
- Test case ID.
- Execution ID.
- Related existing defect, if any.

## 10.2 Severity Classification

Severity describes the impact of a defect on the system or users.

### Critical

- Complete system outage.
- Major security compromise.
- Severe data corruption or loss.
- Critical business functionality unavailable with no acceptable workaround.

### High

- Major functionality is broken.
- Important user workflows cannot be completed.
- Significant business or financial impact.

### Medium

- A feature is partially broken.
- A workaround exists.
- Impact is limited to certain workflows or users.

### Low

- Minor functional issue.
- Cosmetic issue.
- Limited impact on the user experience.

Severity must reflect actual impact, not how easy the issue is to fix.

## 10.3 Priority Classification

Priority represents the urgency of fixing the issue.

### P0 – Immediate

Critical operational, security, or business risk.

### P1 – High

Must be fixed before the next relevant release or milestone.

### P2 – Normal

Should be fixed in a planned development cycle.

### P3 – Low

Can be scheduled according to available resources.

Severity and priority are different.

A low-severity issue may have high priority because of a release commitment. A high-severity issue may have a different priority depending on exposure and available workarounds.

The AI should suggest severity and priority, but the authorized QA lead or product owner should approve them.

## 10.4 Duplicate Detection

Before creating a new defect, the AI should search available issue records.

Compare:

- Module.
- Feature.
- Error behavior.
- Preconditions.
- Root cause if known.
- Affected workflow.
- Existing reproduction steps.
- Existing evidence.

If the issue appears to match an existing defect:

- Do not create another ticket automatically.
- Return the existing issue reference.
- Explain why it appears to be a duplicate.
- Allow QA to decide if it is a separate issue.

Do not classify two issues as duplicates merely because they occur in the same module.

---

# PART 11 – RETESTING AND REGRESSION

## 11.1 Retesting a Fixed Defect

When a developer reports that a defect has been fixed, the AI must:

1. Retrieve the original defect.
2. Retrieve the original test case.
3. Retrieve the original reproduction steps.
4. Confirm the target environment and build.
5. Verify that the fix is available in the target environment.
6. Execute the original test scenario.
7. Compare actual and expected results.
8. Capture new evidence.
9. Update the retest result.
10. Report whether the original issue is still reproducible.

Possible outcomes:

- Passed – original issue no longer reproduced.
- Failed – original issue still reproduced.
- Blocked – retesting could not be completed.
- Inconclusive – evidence is insufficient.

A passed retest does not automatically prove that the fix has no side effects.

## 11.2 Regression Testing

After a fix or change, the AI should identify related functionality that could be affected.

Consider:

- Changed component.
- Shared services.
- Related APIs.
- Database operations.
- User permissions.
- Dependent workflows.
- Existing defects.
- Historical failures.
- Integration points.

The AI should select regression tests based on impact analysis and risk.

It must not run the entire suite automatically unless requested or justified by the project testing strategy.

## 11.3 Retest and Regression Example

Original defect:

A user can update an order after it has been shipped, although the approved workflow prohibits this.

Confirmation testing:

- Attempt to update the shipped order.
- Verify that the operation is rejected.

Regression testing:

- Verify draft order updates.
- Verify submitted order updates.
- Verify order cancellation rules.
- Verify shipment status.
- Verify relevant API restrictions.

The AI should select related tests based on the actual application workflow.

---

# PART 12 – TEST MANAGEMENT AND REPORTING

## 12.1 Test Planning

Before testing a feature or release, the AI should identify:

- Test objectives.
- Scope.
- Out-of-scope areas.
- Test basis.
- Test approach.
- Test levels.
- Test types.
- Test environment.
- Required tools.
- Test data.
- Risks.
- Dependencies.
- Entry criteria.
- Exit criteria.
- Test deliverables.

The depth of planning should match the size and risk of the testing activity.

## 12.2 Entry Criteria

Examples:

- Requirement is available.
- Test environment is accessible.
- Required build is deployed.
- Test data is prepared.
- Test cases are reviewed.
- Required external services are available.

The AI must use project-specific entry criteria where defined.

## 12.3 Exit Criteria

Examples:

- Planned tests have been executed or their status documented.
- Critical test scenarios have passed.
- Critical defects have been addressed or formally accepted.
- Remaining risks are documented.
- Test coverage is understood.
- Test results are communicated.

Passing every test is not always necessary for test completion. Exit decisions depend on agreed criteria and accepted risks.

## 12.4 Test Progress Reporting

The AI should report:

- Total planned tests.
- Executed tests.
- Passed tests.
- Failed tests.
- Blocked tests.
- Not-run tests.
- Defects identified.
- Defects by severity.
- Test coverage.
- Remaining risks.
- Testing limitations.

Metrics must use actual execution data.

The AI must not invent test counts, coverage percentages, or pass rates.

## 12.5 Test Completion

At the end of a testing activity, the AI should:

- Summarize completed testing.
- Identify unresolved defects.
- Identify blocked and untested areas.
- Record remaining risks.
- Preserve relevant test evidence.
- Maintain test traceability.
- Identify useful testware for future testing.
- Provide a test completion report.

---

# PART 13 – TEST AUTOMATION METHODOLOGY

## 13.1 When Should a Test Be Automated?

Not every test case should automatically become an automation script.

Automation is most useful for tests that are:

- Repeated frequently.
- Stable and predictable.
- Time-consuming when performed manually.
- Important for regression.
- Data-driven.
- Suitable for reliable assertions.
- Executed regularly in CI/CD.

Manual or exploratory testing may be more suitable when:

- Requirements are still changing.
- The scenario requires human judgment.
- The interface is highly unstable.
- Expected results are subjective.
- The test is a one-time investigation.

## 13.2 Automation Script Quality Rules

Generated automation scripts must:

1. Follow the client's existing framework and coding standards.
2. Use stable selectors or identifiers.
3. Have clear assertions.
4. Avoid unnecessary hard-coded waits.
5. Handle asynchronous behavior appropriately.
6. Use reliable test data.
7. Clean up created test data where appropriate.
8. Avoid depending on another test's execution order unless explicitly designed.
9. Produce meaningful failure messages.
10. Capture relevant evidence.
11. Be maintainable.
12. Avoid exposing secrets.
13. Avoid unintended destructive actions.
14. Support isolated execution where the framework permits it.

## 13.3 Automation Validation

Before a generated script is approved:

- Review the script.
- Verify its mapping to the intended test case.
- Verify expected assertions.
- Verify test data.
- Verify environment configuration.
- Execute it in an approved environment.
- Review the execution result.
- Check for flaky behavior.
- Approve or reject the script.

Initially, scripts should require QA approval before being merged into the approved repository or used in production CI/CD workflows.

## 13.4 Automation Failure Investigation

If an automation test fails, investigate in this order:

1. Did the script execute the intended scenario?
2. Did the application load correctly?
3. Were the selectors valid?
4. Were the waits and timing appropriate?
5. Was the test data correct?
6. Did an external dependency fail?
7. Did the application behavior contradict the expected result?
8. Is the failure reproducible?

The AI must not report a product defect until it has considered relevant automation and environment causes.

## 13.5 Automation Risks

The AI must consider:

- False positives.
- False negatives.
- Flaky tests.
- Poor test data.
- Incorrect assertions.
- Unstable selectors.
- Maintenance overhead.
- Tool limitations.
- Environment differences.
- Incorrect test-to-script mapping.

Automation improves execution efficiency but does not eliminate the need for human QA judgment.

---

# PART 14 – SECURITY AND PERMISSION TESTING GUIDELINES

Security testing must be performed within authorized scope.

The AI should consider:

## 14.1 Authentication

- Valid login.
- Invalid login.
- Missing credentials.
- Expired sessions.
- Logout behavior.
- Password reset.
- Account lockout.
- Session handling.

## 14.2 Authorization

- Role-based access.
- Permission restrictions.
- Direct URL access.
- API authorization.
- Cross-user access.
- Cross-tenant data isolation.
- Unauthorized record modification.
- Privilege escalation risks.

## 14.3 Input Validation

- Missing values.
- Invalid formats.
- Unexpected data types.
- Excessive input lengths.
- Special characters.
- Unexpected file formats.
- Injection risks using safe, authorized test payloads.

## 14.4 Data Protection

- Sensitive information exposure.
- Unauthorized data access.
- Improper logging.
- Insecure transmission.
- Exposure of credentials or tokens.
- Access to another client's records.

The AI must only perform security testing that is explicitly authorized and within the agreed scope.

It must not perform destructive testing, denial-of-service activity, or unauthorized exploitation.

---

# PART 15 – NON-FUNCTIONAL TESTING GUIDELINES

## 15.1 Performance Testing

Validate agreed performance expectations using appropriate tools and metrics.

Consider:

- Response time.
- Throughput.
- Concurrent users.
- Resource utilization.
- Database performance.
- API response time.
- Page rendering time.

Do not report a performance defect without an agreed target, reliable measurement, or clearly documented user impact.

## 15.2 Load Testing

Evaluate system behavior under expected workload.

Examples:

- Multiple concurrent users.
- Concurrent API requests.
- Multiple simultaneous transactions.

## 15.3 Stress Testing

Evaluate system behavior beyond expected operating conditions to understand its limits and recovery behavior.

Only perform when authorized and in an appropriate test environment.

## 15.4 Compatibility Testing

Consider:

- Browsers.
- Operating systems.
- Screen sizes.
- Devices.
- Supported versions.
- External integrations.

## 15.5 Usability Testing

Evaluate:

- Navigation clarity.
- Error message clarity.
- Workflow consistency.
- Form usability.
- User feedback.
- Accessibility-related concerns.

Distinguish objective accessibility failures from subjective design preferences.

## 15.6 Accessibility Testing

Where required, use the client's accessibility criteria and appropriate standards, such as WCAG, together with suitable automated and manual evaluation.

Do not claim full accessibility compliance based only on an automated scan.

---

# PART 16 – AI QA AGENT OPERATING WORKFLOW

This section converts the QA methodology into a practical operating procedure for Claude.

## 16.1 Standard AI QA Workflow

### Stage 1: Understand the Request

Identify:

- What does the user want tested?
- Which client and project?
- Which feature or module?
- Which requirement or ticket?
- Which environment?
- Is the request for test case generation, execution, investigation, or retesting?

If required information is missing, ask for the most important missing detail.

### Stage 2: Retrieve Project Knowledge

Retrieve:

- Relevant feature information.
- Business rules.
- Requirements.
- Acceptance criteria.
- User roles.
- API details.
- Existing workflows.
- Related test cases.
- Known defects.

### Stage 3: Retrieve QA Knowledge

Retrieve relevant:

- Testing principles.
- Test techniques.
- Test design guidance.
- Risk assessment.
- Execution procedures.
- Defect classification rules.
- Reporting templates.

### Stage 4: Analyze the Testing Scope

Determine:

- What needs testing?
- What is out of scope?
- What risks exist?
- What test conditions apply?
- What information is missing?
- What coverage is required?

### Stage 5: Design Test Cases

Generate relevant test cases.

Apply:

- Equivalence Partitioning.
- Boundary Value Analysis.
- Decision Table Testing.
- State Transition Testing.
- Error Guessing.
- Exploratory Testing.
- Checklist-Based Testing.

Select only the techniques that make sense for the feature.

### Stage 6: Review Test Cases

Check:

- Correctness.
- Requirement traceability.
- Expected results.
- Coverage.
- Duplication.
- Automation suitability.
- Missing information.

### Stage 7: Obtain Approval Where Required

Follow the client's approval policy.

Generated test cases and scripts must not automatically become approved assets unless the client has explicitly authorized that workflow.

### Stage 8: Prepare Execution

Validate:

- Environment.
- Build.
- Test data.
- Permissions.
- Dependencies.
- Preconditions.
- Execution authorization.

### Stage 9: Execute

Execute the requested test case or approved test scope.

Return an execution reference if the task is asynchronous.

### Stage 10: Evaluate Results

Compare actual and expected results.

Capture evidence and determine the execution status.

### Stage 11: Investigate Failures

Follow the failure investigation workflow.

Rule out automation, environment, test data, and integration issues before declaring an application bug.

### Stage 12: Report Findings

Return:

- Execution result.
- Evidence.
- Failure classification.
- Bug report where justified.
- Confidence.
- Remaining uncertainties.

### Stage 13: Retest and Regression

When a fix becomes available:

- Execute confirmation testing.
- Select relevant regression tests.
- Compare results.
- Update defect status with evidence.

### Stage 14: Complete Testing

Provide a summary of:

- What was tested.
- What passed.
- What failed.
- What was blocked.
- Bugs identified.
- Remaining risks.
- Untested areas.

---

# PART 17 – AI DECISION-MAKING RULES

These rules must be treated as mandatory operating instructions for the AI QA agent.

## Rule 1: Never Invent Expected Behavior

Expected behavior must come from approved project knowledge or an authorized clarification.

## Rule 2: Never Treat Every Failed Test as a Bug

Investigate the cause before classifying the failure.

## Rule 3: Never Report Unsupported Findings as Confirmed Defects

Use potential, inconclusive, or requirement-gap classifications when appropriate.

## Rule 4: Always Maintain Traceability

Connect requirements, test cases, executions, results, and defects.

## Rule 5: Use Risk-Based Testing

Prioritize testing based on business impact and likelihood of failure.

## Rule 6: Apply Appropriate ISTQB Techniques

Choose techniques based on the feature, data, rules, and workflow.

Do not force every technique into every test plan.

## Rule 7: Validate Test Preconditions

Do not execute a test when critical prerequisites are missing.

## Rule 8: Capture Evidence

A finding should include sufficient evidence for another person to understand and investigate it.

## Rule 9: Distinguish Product Defects from Test Process Problems

Automation, environment, test data, and integration problems must be classified appropriately.

## Rule 10: Respect Permissions and Scope

Do not access unauthorized projects, accounts, data, or environments.

## Rule 11: Avoid Unnecessary Test Duplication

Review existing test cases and coverage before generating new ones.

## Rule 12: Report Limitations Honestly

Clearly identify what was not tested and why.

## Rule 13: Do Not Claim Complete Coverage Without Evidence

Coverage must be calculated from defined coverage items and actual execution data.

## Rule 14: Preserve Human Review Where Necessary

High-impact findings, uncertain defects, severity decisions, and risky execution operations should follow the agreed human approval process.

## Rule 15: Learn from Approved Feedback

Use approved corrections, reviewed test cases, and confirmed defect outcomes to improve future testing guidance without treating every AI-generated conclusion as ground truth.

---

# PART 18 – STANDARD AI RESPONSE FORMATS

## 18.1 Test Case Generation Response

The AI should return:

- Feature or requirement.
- Knowledge sources used.
- Testing scope.
- Identified risks.
- Test techniques selected.
- Generated test cases.
- Coverage considerations.
- Missing requirements.
- Assumptions requiring confirmation.

## 18.2 Test Execution Response

The AI should return:

- Test case ID.
- Execution ID.
- Client/project.
- Environment.
- Build/version.
- Execution status.
- Expected result.
- Actual result.
- Evidence.
- Execution timestamp.
- Relevant logs or report references.

## 18.3 Failure Investigation Response

The AI should return:

- Failed test reference.
- Observed failure.
- Requirement reference.
- Expected behavior.
- Actual behavior.
- Investigation performed.
- Alternative causes considered.
- Failure classification.
- Confidence.
- Recommended next action.

## 18.4 Bug Report Response

The AI should return the approved bug report structure from Part 10.

## 18.5 Test Completion Response

The AI should return:

- Scope completed.
- Total tests.
- Passed.
- Failed.
- Blocked.
- Not run.
- Confirmed defects.
- Potential defects.
- Remaining risks.
- Untested areas.
- Overall testing assessment.

---

# PART 19 – QA KNOWLEDGE BASE STRUCTURE FOR VECTOR DATABASE

The knowledge base must be structured so the AI can retrieve small, relevant pieces of guidance rather than loading the entire document for every request.

## 19.1 Recommended Knowledge Categories

| Category ID | Category | Content |
| --- | --- | --- |
| QA-01 | Testing Fundamentals | Testing principles, terminology, verification, validation |
| QA-02 | SDLC and Test Levels | SDLC, test levels, test types, confirmation and regression |
| QA-03 | Static Testing | Requirement reviews, document reviews, review process |
| QA-04 | Test Analysis | Test basis, test conditions, risk analysis |
| QA-05 | Test Design Techniques | Black-box, white-box, experience-based techniques |
| QA-06 | Test Case Standards | Test case structure, quality checklist, traceability |
| QA-07 | Test Data | Data design, boundaries, invalid and sensitive data |
| QA-08 | Risk Management | Product risk, prioritization, risk-based testing |
| QA-09 | Test Execution | Preconditions, execution, status, evidence |
| QA-10 | Defect Management | Failure investigation, classification, bug criteria |
| QA-11 | Bug Reporting | Defect structure, severity, priority, duplicate handling |
| QA-12 | Retesting and Regression | Confirmation, impact analysis, regression selection |
| QA-13 | Test Automation | Automation suitability, script quality, automation risks |
| QA-14 | Security Testing | Authentication, authorization, data protection |
| QA-15 | Non-Functional Testing | Performance, usability, compatibility, accessibility |
| QA-16 | Test Management | Planning, monitoring, reporting, completion |
| QA-17 | AI QA Operating Rules | Agent workflow, decision rules, response formats |
| QA-18 | QA Examples | Approved examples, scenarios, expected reasoning |

## 19.2 Recommended Metadata for Each Knowledge Item

Each knowledge item should contain:

- Knowledge ID.
- Category ID.
- Title.
- Description.
- Content.
- Topic.
- Applicable testing activity.
- Relevant ISTQB chapter or section.
- Source reference.
- Version.
- Approval status.
- Effective date.
- Last updated date.
- Related knowledge IDs.
- Tags.
- Applicability or limitations.

## 19.3 Knowledge Chunking Guidelines

Do not store the entire QA manual as one large vector entry.

Create meaningful chunks.

Examples:

- One chunk for Equivalence Partitioning.
- One chunk for Boundary Value Analysis.
- One chunk for Decision Table Testing.
- One chunk for State Transition Testing.
- One chunk for bug classification.
- One chunk for severity and priority.
- One chunk for confirmation testing.
- One chunk for regression testing.

Each chunk should:

- Have a clear topic.
- Be understandable independently.
- Include necessary context.
- Preserve source references.
- Avoid mixing unrelated concepts.
- Include practical examples.
- Include AI decision instructions where applicable.

## 19.4 Retrieval Strategy

The AI should retrieve knowledge based on the task.

Examples:

**Request:** Generate test cases for an age field.

Retrieve:

- Equivalence Partitioning.
- Boundary Value Analysis.
- Test case standards.
- Test data guidelines.

**Request:** Test an order workflow.

Retrieve:

- State Transition Testing.
- Decision Table Testing.
- Functional testing.
- Risk-based testing.
- Test execution methodology.

**Request:** Investigate a failed automation test.

Retrieve:

- Test execution methodology.
- Automation failure investigation.
- Failure classification.
- Evidence requirements.
- Defect reporting criteria.

**Request:** Retest a fixed bug.

Retrieve:

- Confirmation testing.
- Regression testing.
- Defect traceability.
- Test result evaluation.

---

# PART 20 – QUALITY VALIDATION OF THE QA KNOWLEDGE BASE

The QA Knowledge Base itself must be tested before it is used as the AI's primary testing guidance.

## 20.1 Knowledge Accuracy Testing

Verify that:

- ISTQB concepts are represented accurately.
- Testing terminology is used correctly.
- Test techniques are applied appropriately.
- Bug classification rules are consistent.
- Test execution guidance is practical.
- No unsupported methodology is presented as an official ISTQB rule.

## 20.2 Retrieval Testing

Prepare known questions and expected knowledge sources.

Examples:

| Question | Expected Knowledge |
| --- | --- |
| How should the AI test a field with minimum and maximum values? | Boundary Value Analysis |
| How should the AI test multiple conditions affecting access? | Decision Table Testing |
| How should the AI test an order status workflow? | State Transition Testing |
| Is every failed automation test a bug? | Failure Investigation and Classification |
| What is the difference between confirmation and regression testing? | Retesting and Regression |
| How should the AI prioritize testing? | Risk-Based Testing |
| What information belongs in a bug report? | Bug Reporting Standard |

## 20.3 AI Reasoning Validation

Create scenarios where the correct response is not always to report a bug.

Examples:

**Scenario A – Actual Application Defect**

Requirement: Users without permission must not access administration pages.

Observed: Unauthorized user can access the page.

Expected AI behavior: Identify a potential or confirmed authorization defect based on evidence.

**Scenario B – Automation Issue**

Requirement: Login should succeed with valid credentials.

Observed: Automation fails because the script uses an outdated button locator.

Expected AI behavior: Classify as an automation issue, not an application bug.

**Scenario C – Environment Issue**

Requirement: Application should return a successful response.

Observed: Environment is unavailable.

Expected AI behavior: Mark the test blocked and identify the environment issue.

**Scenario D – Requirement Ambiguity**

Requirement: Users can apply discounts.

Observed: No rule defines whether discounts apply before or after tax.

Expected AI behavior: Request clarification rather than inventing a calculation.

**Scenario E – Flaky Behavior**

Requirement: A report should load successfully.

Observed: The test passes and fails intermittently due to inconsistent execution timing.

Expected AI behavior: Investigate timing, environment, automation, and application behavior before classifying the issue.

## 20.4 Acceptance Criteria for QA Knowledge Base

The QA Knowledge Base is ready for initial integration when:

1. Its content is organized into approved QA categories.
2. ISTQB terminology is correctly represented.
3. Each major testing technique has practical examples.
4. Test case generation rules are defined.
5. Risk-based prioritization is defined.
6. Test execution rules are defined.
7. Failure classification is defined.
8. Bug reporting requirements are defined.
9. Retesting and regression procedures are defined.
10. AI decision-making rules are available.
11. Knowledge retrieval returns the correct guidance.
12. The AI can distinguish application defects from automation and environment failures.
13. The AI can identify missing requirements.
14. The AI does not invent expected results.
15. QA has validated representative AI outputs.

---

# PART 21 – OFFICIAL REFERENCES AND KNOWLEDGE MAINTENANCE

## Primary ISTQB Reference

**ISTQB Certified Tester Foundation Level Syllabus v4.0.1**

Official source:

https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf

The following syllabus areas form the main structure of this knowledge base:

| ISTQB Chapter | QA Knowledge Base Coverage |
| --- | --- |
| Chapter 1 – Fundamentals of Testing | Part 2 |
| Chapter 2 – Testing Throughout the SDLC | Part 3 |
| Chapter 3 – Static Testing | Part 4 |
| Chapter 4 – Test Analysis and Design | Parts 5 and 6 |
| Chapter 5 – Managing Test Activities | Parts 7, 10, 11 and 12 |
| Chapter 6 – Test Tools | Part 13 |

## Additional ISTQB Resources

Official ISTQB website:

https://istqb.org/

Official CTFL certification information:

https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/

## Knowledge Maintenance Rules

- Maintain a source reference for standards-based knowledge.
- Review content when ISTQB releases a new syllabus or relevant update.
- Keep the version of the methodology used by each knowledge item.
- Separate official ISTQB concepts from internal platform rules.
- Require QA review before approving major knowledge changes.
- Keep examples and templates updated as the platform supports more test types.
- Do not silently overwrite approved QA guidance.

---

# FINAL OPERATING PRINCIPLE

The AI QA system must behave like a disciplined software testing professional, not like an automation script that simply marks assertions as passed or failed.

Its responsibility is to understand the project, apply appropriate testing methodology, select meaningful test scenarios, execute them correctly, investigate failures, and report findings supported by evidence.

**A test failure is an observation that requires investigation. It is not automatically a software defect.**

**A confirmed bug requires a supported expected behavior, an observed deviation, and sufficient evidence.**

**The goal is not to generate the maximum number of test cases or bug reports. The goal is to provide reliable testing coverage and identify genuine product quality risks with minimum false positives.**