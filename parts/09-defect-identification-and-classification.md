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
