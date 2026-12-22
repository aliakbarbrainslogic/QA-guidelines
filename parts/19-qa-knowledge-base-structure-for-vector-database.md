# PART 19 – QA KNOWLEDGE BASE STRUCTURE FOR VECTOR DATABASE

The knowledge base must be structured so the AI can retrieve small, relevant pieces of guidance rather than loading the entire document for every request.

## 19.1 Recommended Knowledge Categories

| Category ID | Category | Content |
| --- | --- | --- |
| QA-01 | Testing Fundamentals | Testing principles, terminology, verification, validation |
| QA-02 | SDLC and Test Levels | SDLC, test levels, test types, confirmation and regression |
| QA-03 | Static Testing | Requirement reviews, document reviews, review process |
| QA-04 | Test Analysis | Test basis, test conditions, risk analysis |
| QA-05 | Test Design Techniques | Black-box, white-box, experience-based techniques |
| QA-06 | Test Case Standards | Test case structure, quality checklist, traceability |
| QA-07 | Test Data | Data design, boundaries, invalid and sensitive data |
| QA-08 | Risk Management | Product risk, prioritization, risk-based testing |
| QA-09 | Test Execution | Preconditions, execution, status, evidence |
| QA-10 | Defect Management | Failure investigation, classification, bug criteria |
| QA-11 | Bug Reporting | Defect structure, severity, priority, duplicate handling |
| QA-12 | Retesting and Regression | Confirmation, impact analysis, regression selection |
| QA-13 | Test Automation | Automation suitability, script quality, automation risks |
| QA-14 | Security Testing | Authentication, authorization, data protection |
| QA-15 | Non-Functional Testing | Performance, usability, compatibility, accessibility |
| QA-16 | Test Management | Planning, monitoring, reporting, completion |
| QA-17 | AI QA Operating Rules | Agent workflow, decision rules, response formats |
| QA-18 | QA Examples | Approved examples, scenarios, expected reasoning |

## 19.2 Recommended Metadata for Each Knowledge Item

Each knowledge item should contain:

- Knowledge ID.
- Category ID.
- Title.
- Description.
- Content.
- Topic.
- Applicable testing activity.
- Relevant ISTQB chapter or section.
- Source reference.
- Version.
- Approval status.
- Effective date.
- Last updated date.
- Related knowledge IDs.
- Tags.
- Applicability or limitations.

## 19.3 Knowledge Chunking Guidelines

Do not store the entire QA manual as one large vector entry.

Create meaningful chunks.

Examples:

- One chunk for Equivalence Partitioning.
- One chunk for Boundary Value Analysis.
- One chunk for Decision Table Testing.
- One chunk for State Transition Testing.
- One chunk for bug classification.
- One chunk for severity and priority.
- One chunk for confirmation testing.
- One chunk for regression testing.

Each chunk should:

- Have a clear topic.
- Be understandable independently.
- Include necessary context.
- Preserve source references.
- Avoid mixing unrelated concepts.
- Include practical examples.
- Include AI decision instructions where applicable.

## 19.4 Retrieval Strategy

The AI should retrieve knowledge based on the task.

Examples:

**Request:** Generate test cases for an age field.

Retrieve:

- Equivalence Partitioning.
- Boundary Value Analysis.
- Test case standards.
- Test data guidelines.

**Request:** Test an order workflow.

Retrieve:

- State Transition Testing.
- Decision Table Testing.
- Functional testing.
- Risk-based testing.
- Test execution methodology.

**Request:** Investigate a failed automation test.

Retrieve:

- Test execution methodology.
- Automation failure investigation.
- Failure classification.
- Evidence requirements.
- Defect reporting criteria.

**Request:** Retest a fixed bug.

Retrieve:

- Confirmation testing.
- Regression testing.
- Defect traceability.
- Test result evaluation.
