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
