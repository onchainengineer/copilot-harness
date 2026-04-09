---
description: "Audit an API endpoint for security issues"
name: api-security-audit
agent: ask
argument-hint: "Path to the API endpoint file"
---

Audit the API endpoint at `${input:endpointPath:app/api/.../route.ts}` for security issues.

## Check For

### Authentication and Authorization

- Is `requireAuth()` called at the start of the handler?
- For user-scoped resources, does the code verify the authenticated user owns the resource?
- Are admin-only endpoints protected by a role check?
- Could IDOR (Insecure Direct Object Reference) allow accessing other users' data?

### Input Validation

- Is every request body validated with Zod?
- Are query parameters validated?
- Are path parameters validated?
- Are file uploads validated (size, type, content)?

### Injection

- SQL injection: are all queries using parameterized statements (Prisma does this)?
- NoSQL injection: are MongoDB/Redis keys from user input escaped?
- Command injection: are shell commands built from user input? (They should not be.)
- LDAP injection: are LDAP queries built from user input?

### Output

- Is sensitive data (passwords, tokens, internal IDs) excluded from responses?
- Are stack traces and internal errors hidden from clients?
- Are error messages generic enough to not leak info?

### Rate Limiting

- Is rate limiting applied to sensitive operations?
- Is the rate limit per-user and per-IP?

### Secrets

- Are any secrets or credentials hardcoded?
- Are secrets logged anywhere?

### CSRF

- For state-changing operations, is CSRF protection in place (if using cookies)?

## Format

For each issue found:

- **Severity**: Critical / High / Medium / Low
- **Category**: OWASP category (A01, A02, etc.)
- **CWE**: CWE-XXX if applicable
- **Location**: File and line
- **Description**: What is vulnerable
- **Fix**: Concrete code change

If no issues found, report what you checked explicitly.

## Rules

- Prefer false positives over missing real issues
- If something is suspicious but not definitively a bug, flag it for review
- Never say "looks secure" without listing what you checked
