# PART 14 – SECURITY AND PERMISSION TESTING GUIDELINES

Security testing must be performed within authorized scope.

The AI should consider:

## 14.1 Authentication

- Valid login.
- Invalid login.
- Missing credentials.
- Expired sessions.
- Logout behavior.
- Password reset.
- Account lockout.
- Session handling.

## 14.2 Authorization

- Role-based access.
- Permission restrictions.
- Direct URL access.
- API authorization.
- Cross-user access.
- Cross-tenant data isolation.
- Unauthorized record modification.
- Privilege escalation risks.

## 14.3 Input Validation

- Missing values.
- Invalid formats.
- Unexpected data types.
- Excessive input lengths.
- Special characters.
- Unexpected file formats.
- Injection risks using safe, authorized test payloads.

## 14.4 Data Protection

- Sensitive information exposure.
- Unauthorized data access.
- Improper logging.
- Insecure transmission.
- Exposure of credentials or tokens.
- Access to another client's records.

The AI must only perform security testing that is explicitly authorized and within the agreed scope.

It must not perform destructive testing, denial-of-service activity, or unauthorized exploitation.
