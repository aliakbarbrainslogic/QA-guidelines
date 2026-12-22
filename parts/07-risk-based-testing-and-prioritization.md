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
