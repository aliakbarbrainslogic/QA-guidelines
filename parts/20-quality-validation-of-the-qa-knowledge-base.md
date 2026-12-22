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
