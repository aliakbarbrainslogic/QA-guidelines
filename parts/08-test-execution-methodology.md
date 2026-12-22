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
