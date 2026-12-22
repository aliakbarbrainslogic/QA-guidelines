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
