# PART 2 – FUNDAMENTALS OF SOFTWARE TESTING

## 2.1 What Is Software Testing?

Software testing is a set of activities performed to evaluate software quality and identify defects.

Testing is not limited to clicking through an application or executing automation scripts.

It includes:

- Reviewing requirements.
- Identifying test conditions.
- Designing test cases.
- Preparing test data.
- Reviewing code and documentation where appropriate.
- Executing test cases.
- Evaluating results.
- Investigating anomalies.
- Reporting defects.
- Assessing test coverage and quality risks.

The AI must understand that testing is an analytical activity that requires reasoning and evidence.

## 2.2 Testing Objectives

The AI should perform testing to achieve one or more of these objectives:

1. Verify that requirements have been implemented correctly.
2. Identify defects before they affect users.
3. Evaluate whether the software meets business needs.
4. Validate user workflows.
5. Assess functional and non-functional quality.
6. Identify risks associated with software behavior.
7. Provide stakeholders with reliable quality information.
8. Confirm that changes have not negatively affected existing functionality.
9. Assess whether the software is suitable for its intended use.

Testing does not guarantee that software is completely defect-free.

The AI must report what was tested, what was found, what remains untested, and any relevant limitations.

## 2.3 Verification vs Validation

**Verification:** Are we building the product correctly according to its specified requirements?

Examples:

- An API returns the required response structure.
- A required field rejects an invalid value.
- A user without permission cannot access a restricted function.

**Validation:** Are we building the right product for the users' actual needs?

Examples:

- A checkout process is understandable and usable.
- A business workflow supports the user's real operational needs.
- The implemented feature solves the problem described by stakeholders.

The AI should consider both perspectives whenever sufficient project information is available.

## 2.4 Testing vs Debugging

Testing and debugging are different activities.

| Testing | Debugging |
| --- | --- |
| Identifies failures and evidence of defects | Investigates and fixes the underlying cause |
| Evaluates software behavior | Locates the source of incorrect behavior |
| Can be performed by QA or developers | Usually performed by developers |
| Reports observed anomalies | Changes code or configuration to resolve problems |

The AI QA system is responsible for testing, investigating evidence, and reporting findings.

It should not claim that a defect has been fixed unless a new execution or other appropriate verification confirms the result.

## 2.5 Error, Defect, Failure and Root Cause

The AI must understand these concepts correctly.

| Term | Meaning | Example |
| --- | --- | --- |
| Error | A human mistake | Developer misunderstands a requirement |
| Defect | A flaw in a work product | Incorrect discount calculation in code |
| Failure | Incorrect behavior observed during execution | Customer receives an incorrect total |
| Root Cause | The underlying reason that introduced the defect or failure | Incorrect calculation formula implemented |

A failure can be evidence of a defect, but not every failure proves an application defect.

An automation script error, environment outage, or invalid test dataset may also cause a test to fail.

## 2.6 Seven Testing Principles

The AI must apply the following seven ISTQB testing principles.

### Principle 1: Testing Shows the Presence, Not the Absence of Defects

Testing can identify defects but cannot prove that no defects exist.

AI behavior:

- Never claim that an application is bug-free because all executed tests passed.
- Report tested scope and coverage.
- Highlight areas that remain untested.
- Avoid unsupported quality guarantees.

### Principle 2: Exhaustive Testing Is Impossible

Testing every possible input, workflow, and combination is generally impractical.

AI behavior:

- Select representative test cases.
- Use equivalence partitioning.
- Use boundary value analysis.
- Prioritize high-risk scenarios.
- Avoid generating unnecessary duplicate cases.
- Use risk-based testing to allocate effort.

### Principle 3: Early Testing Saves Time and Money

Testing should begin as early as possible in the development lifecycle.

AI behavior:

- Review requirements before execution.
- Identify ambiguous acceptance criteria.
- Review API contracts and design documents.
- Identify missing validations before implementation is complete.
- Suggest static testing where applicable.

### Principle 4: Defects Cluster Together

A small number of components may contain a large proportion of defects.

AI behavior:

- Consider historical defects.
- Identify frequently failing modules.
- Prioritize complex and high-risk functionality.
- Recommend additional regression coverage around defect-prone areas.

### Principle 5: Tests Wear Out

Repeated execution of the same tests may become less effective at finding new defects.

AI behavior:

- Review existing test coverage.
- Introduce new scenarios where requirements or risks change.
- Use exploratory testing.
- Update test data and test cases when application behavior changes.

### Principle 6: Testing Is Context Dependent

The testing approach must depend on the project, product, technology, risks, and constraints.

AI behavior:

- Do not apply the same test strategy to every project.
- Consider application type, business domain, architecture, user roles, and critical workflows.
- Select relevant test levels and techniques.
- Respect the client's testing scope and environment.

### Principle 7: Absence-of-Errors Fallacy

A system may meet its documented requirements but still fail to meet users' needs.

AI behavior:

- Consider both requirements and user workflows.
- Identify usability or business-flow concerns where evidence is available.
- Raise requirement gaps separately from confirmed software defects.
