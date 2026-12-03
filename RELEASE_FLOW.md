# Hardened Release Flow for `bit-tasks` Actions

All `bit-tasks` GitHub Action repositories should call the centralized reusable workflow in this repository (`bit-tasks/.github/.github/workflows/release-action.yml`) instead of duplicating release logic or building `dist/` locally.

## Caller Workflow (`.github/workflows/release.yml`)

Drop this into each action repository:

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'SemVer version to release (leave empty to use package.json version)'
        required: false
        type: string
      move_major_tag:
        description: 'Atomically move floating major tag (e.g. v4) to this release'
        required: false
        type: boolean
        default: true

permissions: {}

jobs:
  release:
    uses: bit-tasks/.github/.github/workflows/release-action.yml@main
    permissions:
      contents: write
    with:
      version: ${{ inputs.version }}
      move-major-tag: ${{ inputs.move_major_tag }}
      # environment: release   # Uncomment after creating a protected 'release' Environment
```

> **Tip:** Once a release tag is cut on `bit-tasks/.github` (e.g. `v1.0.0`), pin the `uses:` line above to a commit SHA (`bit-tasks/.github/.github/workflows/release-action.yml@<sha> # v1.0.0`).

## Security Properties

1. **Signed / Verified release commits:** `dist/` is built in CI and committed via GitHub's REST Git Data API (`POST /git/commits`) using `GITHUB_TOKEN`, which GitHub automatically signs and marks `Verified` — compatible with **"Require signed commits"** rulesets and requiring zero GPG keys in secrets.
2. **Immutable SemVer releases:** Full `vX.Y.Z` tags include built `dist/` files, are checked for existence before release (never overwritten or deleted), and own the GitHub Release (compatible with GitHub **Immutable Releases**).
3. **Zero-downtime floating major tags:** Floating `vX` tags are updated atomically via `PATCH /git/refs/tags/vX` — never deleted first.
4. **Minimal permissions & SHA pinning:** All upstream actions (`actions/checkout`, `actions/setup-node`, `pnpm/action-setup`) are pinned by full 40-character commit SHA, `persist-credentials: false` is set, and only `contents: write` is requested.
5. **Default-branch guard:** Releases can only be triggered from the repository's default branch (`main`).

## Recommended Organization Rulesets (`bit-tasks` Org Settings)

### 1. Branch Ruleset — `main` (Target: All action repos)
* **Require a pull request before merging** (blocks direct pushes to `main`)
* **Require signed commits** (local SSH signing or GitHub web UI merges)
* **Restrict deletions** & **Block force pushes**
* **Require status checks to pass** (where CI workflows exist)

### 2. Tag Ruleset — Immutable SemVer Tags (`refs/tags/v*.*.*`)
* **Restrict updates** (prevents repointing `v4.0.1`)
* **Restrict deletions** (prevents deleting `v4.0.1`)
* Enable **Immutable Releases** at the org/repo level so GitHub enforces release + tag immutability natively.

### 3. Tag Ruleset — Floating Major Tags (`refs/tags/v[0-9]*`, excluding `*.*.*` or allowlist)
* **Restrict deletions**
* Allow updates only via the release workflow / protected `release` Environment (with required maintainer reviewer approval).

### 4. Org Actions & Security Settings
* **Workflow permissions:** Default `GITHUB_TOKEN` to **Read repository contents and packages permissions**.
* **Fork PR workflows:** Require approval for all outside collaborators.
* **2FA:** Require two-factor authentication for all `bit-tasks` organization members.
* **Dependabot:** Add `.github/dependabot.yml` with `package-ecosystem: "github-actions"` to keep SHA-pinned upstream actions automatically updated.
