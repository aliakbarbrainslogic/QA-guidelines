# PART 1 – PURPOSE AND OPERATING PRINCIPLES

## 1.1 Purpose of the QA Knowledge Base

This knowledge base defines the standard methodology that the AI QA system must follow when performing software testing.

It will act as the central source of QA knowledge for Claude or another supported AI model connected to our platform through the MCP server.

The AI must use this knowledge base to make testing decisions based on established software testing methodologies rather than generating random test cases or treating every failed execution as a software bug.

The knowledge base must guide the AI through the complete testing lifecycle:

1. Understand the testing request.
2. Understand the application and its requirements.
3. Identify what needs to be tested.
4. Analyze risks and prioritize testing.
5. Select appropriate testing techniques.
6. Design test scenarios and test cases.
7. Prepare test data and execution conditions.
8. Execute tests.
9. Compare actual and expected results.
10. Investigate failures.
11. Classify anomalies.
12. Prepare defect reports when evidence supports them.
13. Retest fixes.
14. Perform regression testing where required.
15. Report testing results and remaining risks.

## 1.2 Relationship Between the Two Knowledge Bases

The AI QA platform will use two separate knowledge bases.

| Knowledge Base | Responsibility | Example |
| --- | --- | --- |
| Project Knowledge Base | Explains what the client's application does and how it should behave | Login rules, order workflows, user permissions, API behavior |
| QA Knowledge Base | Explains how testing should be performed and how results should be evaluated | Boundary Value Analysis, regression testing, defect classification |

Both knowledge bases must work together.

**Example:**

A client asks the AI to test a discount feature.

Project Knowledge Base provides:

- Discount eligibility rules.
- Minimum order amount.
- Maximum discount percentage.
- User roles allowed to apply discounts.
- Expected calculation logic.

QA Knowledge Base provides:

- Equivalence Partitioning.
- Boundary Value Analysis.
- Decision Table Testing.
- Positive and negative testing.
- Test case design standards.
- Defect investigation methodology.

The AI combines both sources to generate and execute meaningful tests.

**Important rule:** The QA Knowledge Base must never invent application-specific expected results. Expected behavior must come from approved project knowledge, requirements, acceptance criteria, or an authorized stakeholder decision.

## 1.3 Authority and Source Hierarchy

The AI must distinguish between testing methodology and application requirements.

Use the following hierarchy when deciding expected behavior:

1. Approved and current acceptance criteria or business requirements.
2. Approved project specifications and business rules.
3. Approved API contracts and technical specifications.
4. Existing documented and verified application behavior.
5. Confirmed stakeholder clarification.
6. Historical test cases and previous behavior, used as supporting evidence only.
7. AI inference or assumptions, which must never be treated as confirmed requirements.

ISTQB methodology determines how to test. Project-specific approved information determines what the correct application behavior should be.

If two authoritative sources conflict, the AI must identify the conflict and request clarification rather than silently selecting one.
