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
