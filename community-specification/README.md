# Community Specification (template set)

This folder is the theselfhosted organization's canonical copy of the Linux Foundation / Joint Development Foundation **Community Specification** document set — the standard legal, governance, and process framework for developing specifications in a Git repository.

> **This is a template library, not a live Working Group.** Nothing here is filled in for this repository. When you start an actual specification effort, copy these files into a new repository and fill in the fill-in files listed below.

## Provenance

- Upstream: <https://github.com/CommunitySpecification/Community_Specification>
- Fetched: 2026-07-12, upstream commit `38ea05288a08811a093561b229f2ce55e67fbd2f` (2026-05-22)
- All files were copied verbatim except `04-license.md` (see table).

## What each file is, and what to do with it

| File | Status | What it is / what you fill in |
|---|---|---|
| [00-contributor-license-agreement.md](00-contributor-license-agreement.md) | **Verbatim — never modify** | The Community Specification CLA binding participants to the legal and governance terms. Modifying it breaks consistency with every other project using these agreements. |
| [01-community-specification-license-v1.md](01-community-specification-license-v1.md) | **Verbatim — never modify** | The Community Specification License 1.0 itself (copyright + patent terms for the spec). |
| [02-scope.md](02-scope.md) | **Fill in** | The Working Group's scope. This sets the outer bounds of every participant's **patent commitment** — draft it with care (too narrow limits the spec; too broad deters participation). See [ISO's guidance, p.5](https://www.iso.org/files/live/sites/isoorg/files/developing_standards/docs/en/how-to-write-standards.pdf). Scope changes are not retroactive. |
| [03-notices.md](03-notices.md) | **Fill in** | Code of Conduct contacts (list **two named individuals**, not a mailing list), plus running records of license acceptances, withdrawals, and patent exclusion notices. |
| [04-license.md](04-license.md) | **Fill in (house default applied)** | Declares the spec license and the license for embedded/sample code. Upstream defaults to MIT; **the theselfhosted organization's default is Apache-2.0** (permissive with an explicit patent grant, matching the patent-aware spirit of the spec license). Change per project if needed. |
| [05-governance.md](05-governance.md) | Verbatim | Community Specification Governance Policy 1.0 — roles (Maintainer, Editor, Participant), consensus decision-making, due-process requirements, and the Pre-Draft → Draft → Approved specification lifecycle. |
| [06-contributing.md](06-contributing.md) | Verbatim | Community Specification Contribution Policy 1.0 — issue types (Discussion / Proposal / Spec Change), issue lifecycle, and pull request workflow. |
| [07-spec-template.md](07-spec-template.md) | Verbatim (starting point) | The formatting template you draft the specification itself from. |
| [08-code-of-conduct.md](08-code-of-conduct.md) | Verbatim | Contributor Covenant Code of Conduct; enforcement contacts are supplied via `03-notices.md`, so the file itself needs no edits. |

## Instantiating a Working Group (condensed from upstream `getting-started.md`)

1. Create a **new repository** for the specification (one specification per repository).
2. Copy this folder's files into it.
3. Fill in `02-scope.md`, `03-notices.md`, and `04-license.md` as described above.
4. Develop the specification in that repository using `07-spec-template.md`, under the governance and contribution policies.

### Upstream best practices

- **Enable a CLA bot** (e.g. EasyCLA or cla-bot) so the Community Specification CLA is signed before any contribution is merged.
- **Use this framework for specifications, not code.** Keep source code in separate repositories under an OSI-approved open source license (see [../licenses/license-selection.md](../licenses/license-selection.md)).
- **One specification per repository.**
- The framework provides a path to formal standardization: an Approved Specification can be submitted to other standards bodies (ISO, etc.) with Working Group approval.
