# Community Health Files — Strategy

This document explains how GitHub's org-wide "default community health files" feature works, why this repository can't be used for it directly, and the approach this project uses instead.

## How GitHub's default community health files work

GitHub lets an organization publish a single set of community health files that apply automatically to **every repository in the org that doesn't have its own copy**. GitHub checks, in order, for each file type:

1. The file in the individual repository itself (root, `.github/`, or `docs/`, depending on file type).
2. The same file in the organization's special **`.github`** repository.

If a repository has its own `CONTRIBUTING.md`, that wins. If it doesn't, GitHub falls back to the org's `.github` repo. This is the mechanism described in GitHub's docs: [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

**Files GitHub recognizes as defaults:** `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FUNDING.yml`, `SECURITY.md`, `SUPPORT.md`, issue templates (`ISSUE_TEMPLATE/`), the pull request template (`PULL_REQUEST_TEMPLATE.md`), and discussion templates. `GOVERNANCE.md` is **not** one of GitHub's recognized default types — GitHub won't auto-apply it to other repos — but it's still useful to host in the `.github` repo as the canonical, linkable copy for the org's profile and other docs to point to.

## The constraint: the repo must be named exactly `.github`

This only works from a repository literally named **`.github`** under the organization account (e.g. `github.com/theselfhosted/.github`). There is no way to rename or alias this — GitHub looks for that exact repository name. It also doubles as the org's profile repo (`.github/profile/README.md` renders on the organization's homepage).

Because `governance` (this repository) is the nicely-named, discoverable source of truth for policy content, it **cannot itself** be the org-wide defaults repo.

## The approach used here

- **This repository stays canonical.** All policy content — including the live, filled-in community health files — lives under `community-health/live/` in this repo, where it's easy to find, review, and version alongside everything else here.
- **A thin `theselfhosted/.github` repo is the GitHub-mandated mirror.** It exists only to satisfy GitHub's naming requirement. Its contents are pushed automatically by a GitHub Actions workflow in this repository ([.github/workflows/sync-community-health.yml](../.github/workflows/sync-community-health.yml)) whenever files under `community-health/live/` change.
- Individual repositories can still override any file locally (e.g. a repo with unusual supported-versions needs ships its own `SECURITY.md` per [../security/security-policy.md](../security/security-policy.md)) — the org default only fills gaps.

## What gets synced

| File | Recognized by GitHub as a default? |
|---|---|
| `live/CODE_OF_CONDUCT.md` | Yes |
| `live/CONTRIBUTING.md` | Yes |
| `live/SECURITY.md` | Yes |
| `live/SUPPORT.md` | Yes |
| `live/GOVERNANCE.md` | No — hosted for the org profile / cross-linking only |
| `live/FUNDING.yml` | Yes |
| `live/ISSUE_TEMPLATE/*` | Yes |
| `live/PULL_REQUEST_TEMPLATE.md` | Yes |

## One-time setup (manual, not automated by this repo)

1. **Create the `.github` repository** under the `theselfhosted` GitHub account/org: `github.com/theselfhosted/.github` (public, so defaults apply org-wide).
2. **Create a fine-grained personal access token** scoped to only that one repository, with `Contents: Read and write` permission.
3. **Add it as a repository secret** on `theselfhosted/governance` named `COMMUNITY_HEALTH_SYNC_TOKEN` (Settings → Secrets and variables → Actions).
4. Push a change under `community-health/live/` (or run the workflow manually via `workflow_dispatch`) to perform the first sync.
5. Verify: open a different repository under the `theselfhosted` org that has no local `CONTRIBUTING.md`/`SECURITY.md`/etc. and confirm GitHub shows the "Community Standards" checklist as satisfied via the org default, with links pointing at `theselfhosted/.github`.

## Editing workflow

To change a community health file: edit the file under `community-health/live/` in **this** repository and merge to `main`. The sync workflow pushes the update to `theselfhosted/.github` automatically — never edit files directly in the `.github` repo, since those changes would be overwritten on the next sync.
