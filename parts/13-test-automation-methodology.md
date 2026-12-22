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
