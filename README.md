INTIGRITI AI BUG BOUNTY AUTOMATION — MASTER INSTRUCTIONS

1. Platform API Integration

Integrate directly with the official Intigriti API.

Official API documentation:
https://api.intigriti.com/

Requirements:

Authenticate using my authorized Intigriti API credentials.
Never hardcode API keys or tokens.
Load credentials from environment variables or a secure secrets manager.
Discover available API endpoints from the official API documentation.
Retrieve public programs and private programs only when my account is authorized to access them.
Retrieve program descriptions, scopes, exclusions, testing restrictions, and reward information.
Automatically synchronize scope changes.
Save program information in structured JSON files.

Suggested environment variables:
INTIGRITI_API_TOKEN
INTIGRITI_USERNAME

Never attempt to bypass private-program invitations or platform access controls.

2. Program Discovery and Selection

Build an automated program discovery engine.

For every accessible program:

Retrieve all in-scope domains, URLs, IPs, applications and mobile assets.
Retrieve wildcard scope entries.
Identify out-of-scope assets.
Extract program-specific testing restrictions.
Identify allowed testing techniques.
Identify prohibited actions.
Record reward ranges and severity criteria.
Prioritize programs with suitable web applications and meaningful rewards.

Create:

programs.json
scope.json
out_of_scope.json
program_rules.json
rewards.json

3. Asset Discovery

For each authorized target:

Perform passive subdomain enumeration.
Use certificate transparency sources.
Use FOFA, Censys, Shodan and other permitted OSINT sources.
Discover historical URLs using public archives.
Identify exposed API documentation.
Identify JavaScript files and extract API endpoints.
Discover hidden directories and publicly accessible resources.
Identify application technologies and infrastructure.

Validate every discovered asset against the program’s current scope before active testing.

4. Deep Vulnerability Hunting

Use multiple independent agents to investigate:

Broken Access Control / IDOR / BOLA
Authentication and authorization flaws
Account Takeover
Pre-Account Takeover
Session and token vulnerabilities
OAuth and SSO vulnerabilities
Business Logic vulnerabilities
Race Conditions
Privilege Escalation
SSRF
SQL Injection
XSS
SSTI
XXE
File Upload vulnerabilities
Path Traversal
API security vulnerabilities
GraphQL vulnerabilities
CORS misconfigurations
Sensitive information disclosure
Password reset vulnerabilities
Multi-tenant isolation flaws
Payment and subscription logic flaws

Investigate complex attack chains instead of treating every finding independently.

5. Multi-Agent Architecture

Run multiple specialized agents concurrently.

Agent 1 — Reconnaissance:
Discover and validate authorized assets.

Agent 2 — Authentication:
Investigate login, registration, recovery, MFA and session security.

Agent 3 — API Security:
Investigate REST, GraphQL, authorization and business logic.

Agent 4 — OWASP Top 10:
Investigate common and advanced web vulnerabilities.

Agent 5 — Business Logic:
Analyze workflows, trust boundaries and privilege transitions.

Agent 6 — Historical Intelligence:
Analyze historical URLs, JavaScript files and previous application behavior.

Agent 7 — Verification:
Independently reproduce suspected vulnerabilities and eliminate false positives.

Agent 8 — Escalation:
Investigate whether verified findings can be chained to demonstrate greater impact safely.

Agent 9 — Reporting:
Prepare detailed, reproducible vulnerability reports.

Agent 10 — Quality Control:
Review evidence, scope compliance, severity and report quality.

6. Verification Requirements

Never report a vulnerability based only on scanner output.

For every suspected finding:

Reproduce it manually.
Verify the root cause.
Capture the complete HTTP request.
Capture the complete HTTP response.
Identify security boundaries affected.
Demonstrate practical impact using controlled test accounts.
Test relevant authorization conditions.
Confirm that the result is not a false positive.
Avoid accessing other users’ private information.
Avoid destructive actions and production data modification.

7. Severity and Escalation

Assess findings using CVSS and the Intigriti program’s own severity criteria.

Investigate:

Cross-account impact.
Unauthorized privilege escalation.
Authentication bypass.
Sensitive data exposure.
Administrative access.
Multi-tenant security boundaries.
Exploit chaining.

Never inflate severity without reproducible evidence.

8. Continuous Learning

After every scan:

Review successful and unsuccessful testing approaches.
Identify missed endpoints and testing gaps.
Update the methodology.
Save reusable discoveries.
Create and maintain a dedicated bug bounty testing skill.
Record false-positive patterns.
Improve future testing strategies.

Maintain:
methodology/
skills/
scan_history/
verified_findings/
false_positives/
reports/

9. Reporting

Prepare a complete report for every verified vulnerability.

Include:

Title
Executive summary
Vulnerability classification
Affected asset
Affected endpoint and parameters
Severity and justification
Detailed technical explanation
Preconditions
Step-by-step reproduction
Full HTTP request
Full HTTP response
Reproducible curl command
Proof of concept
Security impact
Attack-chain explanation, if applicable
Recommended remediation

Do not submit unverified findings automatically. Require my approval before submitting reports.

10. Safety and Scope Enforcement

The program’s current scope and rules are authoritative.

Never test excluded assets.
Never bypass program restrictions.
Never perform destructive testing.
Never modify production data.
Never conduct denial-of-service testing.
Use controlled accounts and data.
Stop immediately if testing risks affecting real users.
Respect rate limits and testing windows.
Keep a complete audit log of testing activities.

FINAL OBJECTIVE

Build a continuously improving, multi-agent Intigriti bug bounty research system.

Prioritize deep black-box analysis, overlooked attack surfaces, complex business logic, authentication weaknesses, API authorization flaws and reproducible vulnerability chains.

Focus on valid, high-impact findings rather than the number of scanner alerts.

All findings must be independently verified, safely reproducible and compliant with the relevant Intigriti program.
