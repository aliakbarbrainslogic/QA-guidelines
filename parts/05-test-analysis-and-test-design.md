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
