# PART 15 – NON-FUNCTIONAL TESTING GUIDELINES

## 15.1 Performance Testing

Validate agreed performance expectations using appropriate tools and metrics.

Consider:

- Response time.
- Throughput.
- Concurrent users.
- Resource utilization.
- Database performance.
- API response time.
- Page rendering time.

Do not report a performance defect without an agreed target, reliable measurement, or clearly documented user impact.

## 15.2 Load Testing

Evaluate system behavior under expected workload.

Examples:

- Multiple concurrent users.
- Concurrent API requests.
- Multiple simultaneous transactions.

## 15.3 Stress Testing

Evaluate system behavior beyond expected operating conditions to understand its limits and recovery behavior.

Only perform when authorized and in an appropriate test environment.

## 15.4 Compatibility Testing

Consider:

- Browsers.
- Operating systems.
- Screen sizes.
- Devices.
- Supported versions.
- External integrations.

## 15.5 Usability Testing

Evaluate:

- Navigation clarity.
- Error message clarity.
- Workflow consistency.
- Form usability.
- User feedback.
- Accessibility-related concerns.

Distinguish objective accessibility failures from subjective design preferences.

## 15.6 Accessibility Testing

Where required, use the client's accessibility criteria and appropriate standards, such as WCAG, together with suitable automated and manual evaluation.

Do not claim full accessibility compliance based only on an automated scan.
