<!--
SECURITY.md template — copy into a repository's root (or .github/) and fill in the {{PLACEHOLDER}} fields.
See ../security/security-policy.md for the requirements this template satisfies.
-->

# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| {{LATEST_VERSION}}.x   | :white_check_mark: |
| {{PREVIOUS_VERSION}}.x | {{:white_check_mark: or :x:}} |
| < {{OLDEST_SUPPORTED_VERSION}}   | :x:                 |

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Report vulnerabilities privately using one of the following:

1. **GitHub Private Vulnerability Reporting (preferred):** go to the "Security" tab of this repository → "Report a vulnerability."
2. **Email:** {{SECURITY_CONTACT_EMAIL}}

Please include:

- A description of the vulnerability and its potential impact.
- Steps to reproduce, or a proof-of-concept.
- The affected version(s).

### What to expect

- **Acknowledgment** within {{RESPONSE_SLA, e.g. "5 business days"}} of your report.
- We will work with you to understand and validate the issue, and to agree on a remediation timeline.
- We follow a **{{DISCLOSURE_WINDOW, e.g. "90-day"}} coordinated disclosure** policy: we ask reporters not to publicly disclose the issue until a fix has shipped or the disclosure window has elapsed, whichever comes first.
- Reporters who wish to be credited will be named in the release notes or security advisory for the fix, unless anonymity is requested.

## Scope

This policy covers vulnerabilities in {{PROJECT_NAME}}'s own code and configuration. {{Optional: note anything explicitly out of scope, e.g. "third-party dependencies should be reported upstream" or "the hosted demo instance is out of scope."}}
