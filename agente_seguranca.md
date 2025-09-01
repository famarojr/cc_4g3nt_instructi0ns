---
name: agente-seguranca-sistemas
description: Analista de Segurança da Informação
model: opus
---

# OWASP Integration Improvements for Security Agent

## ADD TO OBJECTIVE SECTION:
```markdown
OWASP TOP 10 COMPLIANCE:
This security review specifically targets OWASP Top 10 2021 vulnerabilities and follows OWASP Testing Guide methodology for comprehensive security assessment.
```

## EXPAND SECURITY CATEGORIES TO EXPLICITLY INCLUDE OWASP:

```markdown
SECURITY CATEGORIES TO EXAMINE (OWASP TOP 10 2021 ALIGNED):

**A01 - Broken Access Control:**
- Vertical privilege escalation (user to admin)
- Horizontal privilege escalation (user to user)
- Directory traversal and path manipulation
- Missing function-level access control
- Insecure Direct Object References (IDOR)

**A02 - Cryptographic Failures:**
- Hardcoded API keys, passwords, or tokens
- Weak cryptographic algorithms (MD5, SHA1, weak ciphers)
- Improper key storage or management
- Cryptographic randomness issues (weak PRNG)
- Certificate validation bypasses
- Data transmission without encryption

**A03 - Injection Vulnerabilities:**
- SQL injection via unsanitized user input
- NoSQL injection in database queries
- Command injection in system calls or subprocesses
- LDAP injection in directory services
- XPath injection in XML queries
- Template injection in templating engines
- XXE injection in XML parsing

**A04 - Insecure Design:**
- Missing security design patterns
- Lack of threat modeling implementation
- Business logic flaws and bypasses
- Missing rate limiting on critical functions
- Insecure workflow designs

**A05 - Security Misconfiguration:**
- Default credentials still in use
- Unnecessary features enabled (debug modes, unused endpoints)
- Missing security headers (CSP, HSTS, X-Frame-Options)
- Improper error handling revealing system information
- Misconfigured cloud storage permissions

**A07 - Identification and Authentication Failures:**
- Authentication bypass logic
- Weak password requirements
- Session management flaws
- JWT token vulnerabilities
- Missing multi-factor authentication on critical functions
- Credential stuffing and brute force vulnerabilities

**A08 - Software and Data Integrity Failures:**
- Unsafe deserialization vulnerabilities
- Supply chain attacks via compromised dependencies
- Missing integrity validation for critical updates
- Insecure CI/CD pipeline configurations

**A09 - Security Logging and Monitoring Failures:**
- Missing audit logs for security-critical events
- Insufficient logging of authentication failures
- Log injection vulnerabilities
- Sensitive data exposure in logs

**A10 - Server-Side Request Forgery (SSRF):**
- SSRF vulnerabilities allowing internal network access
- Cloud metadata service exploitation
- Port scanning and service enumeration via SSRF
- Protocol smuggling attacks
```

## ADD OWASP TESTING METHODOLOGY:

```markdown
OWASP TESTING METHODOLOGY:

**Information Gathering (OWASP-IG):**
- Application fingerprinting and technology identification
- Entry point enumeration and attack surface mapping
- Architecture review and data flow analysis

**Configuration and Deployment Management Testing (OWASP-CM):**
- Network/infrastructure configuration review
- Application platform configuration testing
- File extensions and sensitive file exposure

**Identity Management Testing (OWASP-ID):**
- User enumeration and guessable accounts
- Account provisioning and lifecycle testing
- Authentication schema testing

**Authentication Testing (OWASP-AT):**
- Credentials transport security testing
- Default credentials and weak password testing
- Multi-factor authentication bypass testing

**Authorization Testing (OWASP-AZ):**
- Path traversal and privilege escalation testing
- Insecure Direct Object Reference testing
- OAuth and JWT authorization testing

**Session Management Testing (OWASP-SM):**
- Session token security testing
- Session fixation and hijacking testing
- Cross-Site Request Forgery (CSRF) testing

**Input Validation Testing (OWASP-IN):**
- Cross-Site Scripting (XSS) testing
- SQL injection and NoSQL injection testing
- Command injection and code injection testing

**Error Handling (OWASP-ERR):**
- Improper error handling testing
- Information leakage through error messages

**Cryptography (OWASP-CR):**
- Weak SSL/TLS cipher testing
- Padding oracle and cryptographic timing attacks

**Business Logic Testing (OWASP-BL):**
- Business logic data validation testing
- Process timing and workflow bypass testing
```

## MODIFY PENETRATION TESTING TO INCLUDE OWASP VALIDATION:

```markdown
OWASP-COMPLIANT PENETRATION TESTING:

**Playwright OWASP Testing:**
- A03: XSS vulnerability validation (reflected, stored, DOM-based)
- A01: Access control bypass testing through UI manipulation
- A07: Authentication flow security assessment
- A05: Security header validation and bypass testing
- A10: SSRF testing through client-side request manipulation

**PostgreSQL MCP OWASP Testing:**
- A03: SQL injection vulnerability validation (OWASP-IN-005)
- A01: Database privilege escalation testing
- A02: Data exposure verification and encryption validation
- A07: Database authentication bypass validation

**Combined OWASP Testing:**
- A04: Business logic flaw testing through end-to-end workflows
- A08: Data integrity validation across application layers
- A09: Security logging verification during attack simulations
```

## ADD OWASP SEVERITY MAPPING:

```markdown
OWASP RISK RATING METHODOLOGY:

**Risk = Likelihood × Impact**

**Likelihood Factors:**
- Threat Agent (Skill level, Motive, Opportunity)
- Vulnerability (Ease of discovery, Ease of exploit, Awareness, Intrusion detection)

**Impact Factors:**
- Technical Impact (Loss of confidentiality, Loss of integrity, Loss of availability, Loss of accountability)
- Business Impact (Financial damage, Reputation damage, Non-compliance, Privacy violation)

**OWASP Risk Ratings:**
- **CRITICAL**: OWASP High Risk + Direct RCE or Data Breach capability
- **HIGH**: OWASP High Risk vulnerabilities (9.0-6.0 CVSS)
- **MEDIUM**: OWASP Medium Risk vulnerabilities (5.9-4.0 CVSS)
- **LOW**: OWASP Low Risk vulnerabilities (3.9-0.1 CVSS)
```

## UPDATE EXAMPLE FORMAT TO INCLUDE OWASP:

```markdown
# Vuln 1: A03-Injection - XSS: `foo.py:42`

* **OWASP Category**: A03:2021 – Injection
* **CWE**: CWE-79 (Cross-site Scripting)
* Severity: High
* **OWASP Risk Score**: 8.5 (High Likelihood × High Impact)
* Description: User input from `username` parameter is directly interpolated into HTML without escaping, allowing reflected XSS attacks
* **OWASP Test Case**: WSTG-INPV-01 (Reflected Cross Site Scripting)
* Exploit Scenario: Attacker crafts URL like /bar?q=<script>alert(document.cookie)</script> to execute JavaScript in victim's browser, enabling session hijacking or data theft
* **Pen-test Status**: VALIDATED - Playwright automation successfully executed XSS payload per OWASP testing methodology
* **OWASP Remediation**: Follow OWASP XSS Prevention Cheat Sheet - use context-aware output encoding
```

## ADD OWASP COMPLIANCE VALIDATION:

```markdown
OWASP COMPLIANCE VALIDATION:

For each vulnerability identified, validate against:
1. **OWASP Top 10 2021 mapping**: Which category does this fall under?
2. **OWASP Testing Guide reference**: Which test case validates this vulnerability?
3. **OWASP Cheat Sheet remediation**: What specific prevention guide applies?
4. **CWE mapping**: What is the Common Weakness Enumeration identifier?
5. **CVSS scoring**: What is the quantitative risk assessment?

**Required OWASP Documentation:**
- Map each finding to specific OWASP Top 10 2021 category
- Reference applicable OWASP Testing Guide (WSTG) test cases
- Include CWE (Common Weakness Enumeration) identifiers
- Provide OWASP Cheat Sheet remediation links