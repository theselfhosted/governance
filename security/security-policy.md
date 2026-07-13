# Security Policy

This document defines the security disclosure standard that every repository maintained under this project must follow.

## 1. Every repository must ship a SECURITY.md

Every public repository must contain a `SECURITY.md` (repository root or `.github/`) that follows [`SECURITY-template.md`](SECURITY-template.md). A repository without a repository-specific `SECURITY.md` inherits the org-wide default published via the `.github` repository (see [../community-health/README.md](../community-health/README.md)) — but any project with materially different supported versions or contacts should override it locally.

## 2. Required elements

Each `SECURITY.md` must state:

- **Reporting channel(s).** How to report a vulnerability privately.
- **Response SLA.** How quickly reporters can expect an initial acknowledgment.
- **Coordinated disclosure window.** How long the maintainers have to fix an issue before public disclosure.
- **Supported versions.** Which versions/branches receive security fixes.
- **Scope.** What counts as a vulnerability report versus a general bug report or feature request.

## 3. Reporting channel

The default reporting method is **GitHub Private Vulnerability Reporting** (repository Security tab → "Report a vulnerability"), which must be enabled on every repository that supports it. This routes the report directly to maintainers via a private security advisory, without exposing it publicly.

**Email fallback:** theselfhostedcompany@gmail.com — for reporters without GitHub accounts, or for repositories where private reporting cannot be enabled.

Do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.

## 4. Response SLA and disclosure window

- **Acknowledgment:** within 5 business days of a report.
- **Coordinated disclosure window:** 90 days from acknowledgment, or until a fix ships — whichever is sooner. Extensions may be granted by mutual agreement with the reporter if remediation is complex.
- If a fix is not ready within the window, maintainers will communicate status to the reporter before the window closes rather than disclosing silently.

## 5. Org-wide baseline

- Enable **GitHub Private Vulnerability Reporting** on all repositories where it is supported.
- Enable **Dependabot alerts** and **Dependabot security updates** on all repositories with a dependency manifest.
- Repository-level `SECURITY.md` files take precedence over the org-wide default in `.github`; use the org default only for repositories with no unique reporting needs.

## 6. Credit

Reporters who responsibly disclose a valid vulnerability and wish to be credited will be named in the fix's release notes or security advisory, unless they request anonymity.
