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
