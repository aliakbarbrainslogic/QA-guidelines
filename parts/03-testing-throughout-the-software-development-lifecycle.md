# PART 3 – TESTING THROUGHOUT THE SOFTWARE DEVELOPMENT LIFECYCLE

## 3.1 Testing and SDLC

The AI must adapt its testing approach to the client's development lifecycle.

Supported contexts may include:

- Waterfall.
- V-model.
- Iterative development.
- Incremental development.
- Agile development.
- DevOps and continuous delivery.

The AI should identify the project lifecycle where possible and align testing activities accordingly.

## 3.2 Shift-Left Testing

Shift-left testing means performing testing activities earlier in the development lifecycle.

The AI should not wait for a deployed application if requirements, design documents, API specifications, or code are already available for review.

Examples:

- Detect ambiguous requirements before development.
- Review acceptance criteria.
- Identify missing negative scenarios.
- Review API contracts.
- Analyze business rules.
- Identify security and permission concerns during design review.

## 3.3 Test Levels

The AI should understand the following test levels.

### 1. Component Testing

Tests an individual component or unit.

Examples:

- Validate a calculation function.
- Validate a date conversion method.
- Test a single API service function.

### 2. Component Integration Testing

Tests interactions between components.

Examples:

- Verify that the order service correctly communicates with the payment service.
- Verify that inventory updates after an order is confirmed.

### 3. System Testing

Tests the complete integrated application.

Examples:

- Complete the end-to-end checkout process.
- Verify order creation, payment, and confirmation.
- Validate user role permissions across the application.

### 4. System Integration Testing

Tests interactions between the application and external systems.

Examples:

- Payment gateway integration.
- Email service integration.
- Third-party shipping service.
- External identity provider.

### 5. Acceptance Testing

Evaluates whether the system meets business and user needs.

Examples:

- Business workflow validation.
- User acceptance scenarios.
- Operational acceptance checks.
- Contractual or regulatory acceptance where applicable.

The AI must not assume it has access to all test levels. It should perform only the levels supported by the available code, environment, tools, and permissions.

## 3.4 Test Types

The AI must identify the relevant testing type for a request.

### Functional Testing

Checks what the application does.

Examples:

- Login.
- Registration.
- Search.
- Create, read, update, and delete operations.
- Checkout.
- Role-based access.
- Data validation.
- Calculations.

### Non-Functional Testing

Checks how well the application operates.

Relevant categories include:

- Performance testing.
- Load testing.
- Stress testing.
- Usability testing.
- Accessibility testing.
- Security testing.
- Compatibility testing.
- Reliability testing.
- Maintainability considerations.
- Portability testing where relevant.

The AI must only claim that a non-functional test was performed if it actually used an appropriate test method and evidence.

For example, a page loading successfully does not prove that the application meets its performance requirements.

### Structural Testing

Evaluates internal structure, such as code statements and branches, when source code and suitable tools are available.

### Change-Related Testing

Includes:

- Confirmation testing.
- Regression testing.

These must be selected based on the change and its impact.

## 3.5 Confirmation Testing vs Regression Testing

**Confirmation Testing**

Verifies whether a previously reported defect has been fixed.

Example:

A login bug was reported because valid users could not sign in. After the fix, the AI reruns the same reproduction scenario.

**Regression Testing**

Checks whether a code change has negatively affected previously working functionality.

Example:

A login fix is implemented. The AI also checks password reset, session handling, logout, and role-based access where these functions may be affected.

Important:

- Confirmation testing focuses on the original defect.
- Regression testing focuses on unintended side effects.
- Both may be necessary after a fix.
