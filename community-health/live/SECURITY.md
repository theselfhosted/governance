# Security Policy

This is the organization-wide default security policy. It applies to any repository under the theselfhosted organization that does not ship its own `SECURITY.md`. See [security/security-policy.md](../../security/security-policy.md) for the full policy this is based on.

## Supported Versions

Unless a repository states otherwise in its own `SECURITY.md`, only the latest released version of each project receives security fixes.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Report vulnerabilities privately using one of the following:

1. **GitHub Private Vulnerability Reporting (preferred):** go to the "Security" tab of the affected repository → "Report a vulnerability."
2. **Email:** theselfhostedcompany@gmail.com

Please include a description of the vulnerability, steps to reproduce or a proof-of-concept, and the affected version(s).

### What to expect

- **Acknowledgment** within 5 business days of your report.
- We follow a **90-day coordinated disclosure** policy: we ask reporters not to publicly disclose the issue until a fix has shipped or the disclosure window has elapsed, whichever comes first.
- Reporters who wish to be credited will be named in the release notes or security advisory for the fix, unless anonymity is requested.

## Scope

This default policy covers vulnerabilities in the organization's own code and configuration across its repositories. Third-party dependencies should be reported to their respective upstream maintainers.
