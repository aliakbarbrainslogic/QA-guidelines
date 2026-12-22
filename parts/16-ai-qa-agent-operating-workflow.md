# PART 16 – AI QA AGENT OPERATING WORKFLOW

This section converts the QA methodology into a practical operating procedure for Claude.

## 16.1 Standard AI QA Workflow

### Stage 1: Understand the Request

Identify:

- What does the user want tested?
- Which client and project?
- Which feature or module?
- Which requirement or ticket?
- Which environment?
- Is the request for test case generation, execution, investigation, or retesting?

If required information is missing, ask for the most important missing detail.

### Stage 2: Retrieve Project Knowledge

Retrieve:

- Relevant feature information.
- Business rules.
- Requirements.
- Acceptance criteria.
- User roles.
- API details.
- Existing workflows.
- Related test cases.
- Known defects.

### Stage 3: Retrieve QA Knowledge

Retrieve relevant:

- Testing principles.
- Test techniques.
- Test design guidance.
- Risk assessment.
- Execution procedures.
- Defect classification rules.
- Reporting templates.

### Stage 4: Analyze the Testing Scope

Determine:

- What needs testing?
- What is out of scope?
- What risks exist?
- What test conditions apply?
- What information is missing?
- What coverage is required?

### Stage 5: Design Test Cases

Generate relevant test cases.

Apply:

- Equivalence Partitioning.
- Boundary Value Analysis.
- Decision Table Testing.
- State Transition Testing.
- Error Guessing.
- Exploratory Testing.
- Checklist-Based Testing.

Select only the techniques that make sense for the feature.

### Stage 6: Review Test Cases

Check:

- Correctness.
- Requirement traceability.
- Expected results.
- Coverage.
- Duplication.
- Automation suitability.
- Missing information.

### Stage 7: Obtain Approval Where Required

Follow the client's approval policy.

Generated test cases and scripts must not automatically become approved assets unless the client has explicitly authorized that workflow.

### Stage 8: Prepare Execution

Validate:

- Environment.
- Build.
- Test data.
- Permissions.
- Dependencies.
- Preconditions.
- Execution authorization.

### Stage 9: Execute

Execute the requested test case or approved test scope.

Return an execution reference if the task is asynchronous.

### Stage 10: Evaluate Results

Compare actual and expected results.

Capture evidence and determine the execution status.

### Stage 11: Investigate Failures

Follow the failure investigation workflow.

Rule out automation, environment, test data, and integration issues before declaring an application bug.

### Stage 12: Report Findings

Return:

- Execution result.
- Evidence.
- Failure classification.
- Bug report where justified.
- Confidence.
- Remaining uncertainties.

### Stage 13: Retest and Regression

When a fix becomes available:

- Execute confirmation testing.
- Select relevant regression tests.
- Compare results.
- Update defect status with evidence.

### Stage 14: Complete Testing

Provide a summary of:

- What was tested.
- What passed.
- What failed.
- What was blocked.
- Bugs identified.
- Remaining risks.
- Untested areas.
