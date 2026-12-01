---
type: "Operations Reference"
title: "CI/CD Operations and Release Management"
description: "Operational runbook for CI/CD workflows, troubleshooting, and release procedures."
tags: [ci, cd, release, automation, github-actions, pypi]
verified:
  - by: openwiki/0.5.0
    at: 2026-12-01T08:22:28.733Z
sources:
  - id: openwiki-source-6445599f26c9a35886c1c46e
    resource: repo://.github/PULL_REQUEST_TEMPLATE.md
  - id: openwiki-source-34e57b5a3a0c875639ab72a7
    resource: repo://.github/scripts/check_diff.py
  - id: openwiki-source-c92cc62695c6def991956428
    resource: repo://.github/workflows/_release.yml
  - id: openwiki-source-6e3a52c89729b5704dbd7eec
    resource: repo://.github/workflows/check_diffs.yml
  - id: openwiki-source-9069a5dd5fbb579fbd5470ce
    resource: repo://.github/workflows/integration_tests.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-f8781d847f6481a966a44a68
    resource: repo://.github/workflows/pr_labeler.yml
  - id: openwiki-source-12805fbf767dc2a3e238645e
    resource: repo://.github/workflows/pr_lint.yml
generated: { by: "openwiki/0.5.0", at: "2026-12-01T08:22:28.733Z" }
---

## Overview

LangChain's CI/CD infrastructure centers on three interconnected GitHub Actions workflows that enforce code quality, compatibility, and release safety. The system uses **intelligent change detection** to run only tests affected by code changes, **matrix testing** across Python versions and Pydantic variants, and **strict release gates** that validate packages before publishing to PyPI.

### Core Components

The system comprises:

1. **PR CI (`check_diffs.yml`)** — Runs on every PR/push to main, detects changed files, and dynamically selects affected test suites
2. **Scheduled Integration Tests (`integration_tests.yml`)** — Daily remote API testing with live credentials to catch breaking changes in external dependencies
3. **Release Workflow (`_release.yml`)** — Publishes to PyPI, validates versions, tests against prior published partners, and requires environment approval

---

## PR CI: Intelligent Change Detection & Matrix Testing

### Workflow: `check_diffs.yml`

The primary PR CI workflow runs on every pull request and push to master. Its core responsibility is **detecting which packages changed and mapping those changes to appropriate test configurations**.

**Trigger:** Pull requests, merges to master, merge queue participation
**Key Features:**
- Cancels redundant runs (concurrency with `cancel-in-progress: true`)
- Reads-only permission level for security
- Runs on `ubuntu-latest` with frozen/read-only UV cache

### Change Detection: `check_diff.py`

The script analyzes git diffs to determine which directories need testing. It:

1. **Maps file changes to package directories**
   - Treats `libs/core`, `libs/langchain`, `libs/text-splitters`, `libs/langchain_v1`, and `libs/model-profiles` as core packages
   - Partner packages live in `libs/partners/{name}/`
   - Maps each changed file to one or more affected directories

2. **Builds a dependency graph**
   - Reads `pyproject.toml` from all packages to track dependencies
   - Loads extended dependencies from `extended_testing_deps.txt` for partner packages
   - Identifies which packages depend on changed packages (e.g., when `libs/core` changes, all dependents must also be tested)
   - Removes ignored partners (e.g., huggingface, due to CI instability) from dependent cascades

3. **Handles infrastructure changes conservatively**
   - Changes to `.github/workflows/`, `.github/tools/`, `.github/actions/`, or `.github/scripts/check_diff.py` trigger extended tests on all core packages (`libs/core`, `libs/text-splitters`, `libs/langchain`, `libs/langchain_v1`, `libs/model-profiles`)
   - This ensures CI/CD infrastructure changes don't break package testing

4. **Handles large diffs**
   - If ≥300 files changed (diff truncation), runs all tests to ensure no test skips occur due to incomplete information

5. **Configures performance benchmarks**
   - CPU simulation mode is default for most packages; walltime mode for CPU-intensive packages: `libs/core`, `libs/partners/fireworks`, `libs/partners/openai`

### Output: Dynamic Test Matrix

The `build` job outputs JSON test matrices for seven parallel jobs:

- **lint** — Linting configurations for affected packages
- **test** — Unit test configurations with Python version matrix
- **test-pydantic** — Pydantic compatibility tests (2.0 through max compatible version)
- **extended-tests** — Extended test suites requiring additional dependencies
- **compile-integration-tests** — Compile-time checks for integration tests (no actual execution)
- **vcr-tests** — VCR cassette-backed integration tests in playback-only mode
- **dependencies** — Dependency compatibility checks

Each configuration includes `working-directory` and `python-version` (or `pydantic-version` for Pydantic tests).

### Python Version Matrix

The script generates different Python version matrices per package type:

- **libs/core**: Tests on Python 3.11, 3.12, 3.13, 3.14 (full matrix for foundational stability)
- **All other packages** (including openai and perplexity): Tests on Python 3.11, 3.14 (reduced matrix to save CI time)

### Pydantic Compatibility Testing

For packages using Pydantic, the script:

1. Reads `uv.lock` files to determine the maximum Pydantic version currently locked
2. Reads `pyproject.toml` to determine the minimum supported Pydantic version
3. Generates a test configuration for each compatible minor version (e.g., `2.0.0`, `2.1.0`, ..., `2.10.0`)
4. Only includes minor versions compatible with both the package and `libs/core`

This ensures the package works across its entire declared Pydantic version range.

### Parallel Jobs Triggered

Once the `build` job outputs the matrices, seven jobs run in parallel (if not empty):

#### 1. Lint Job
- Runs `_lint.yml` reusable workflow
- Per package: Python version from matrix
- Checks code style, type hints, and formatting

#### 2. Unit Test Job
- Runs `_test.yml` reusable workflow
- Matrix: `working-directory` × `python-version`
- Executes `make tests` with unit test dependencies

#### 3. Pydantic Compatibility Tests
- Runs `_test_pydantic.yml` reusable workflow
- Matrix: `working-directory` × `pydantic-version`
- Installs pinned Pydantic version and runs `make tests`

#### 4. Extended Tests
- Runs in same workflow (not reusable)
- Installs extended test dependencies from `extended_testing_deps.txt`
- Executes `make extended_tests`
- Verifies working directory is clean (no uncommitted changes)

#### 5. Compile Integration Tests
- Runs `_compile_integration_test.yml` reusable workflow
- Compiles integration tests without executing them (faster feedback)
- Command: `pytest -m compile tests/integration_tests`

#### 6. VCR Cassette Tests
- Runs `_test_vcr.yml` reusable workflow
- Only for packages with VCR cassettes: `libs/partners/openai`
- Runs integration tests in playback-only mode (uses cached HTTP responses, no API keys)
- Detects stale cassettes that don't match actual API responses

#### 7. Release Option Validation
- `check-release-options` job validates that `_release.yml` dropdown options match actual package directories
- Ensures release workflow stays in sync with repository structure

---

## PR Labeling System

### Workflow: `pr_labeler.yml`

Automatically applies labels to PRs based on contributor type, file changes, PR size, and title patterns.

**Trigger:** PR opened, synchronized, reopened, or edited
**Key Security:**
- Uses `pull_request_target` to avoid checking out untrusted code
- Generates GitHub App token only for membership checks
- Uses standard `GITHUB_TOKEN` for label mutations

### Labeling Rules

The workflow applies labels in this order:

1. **Contributor Classification** (on `opened` only)
   - Checks org membership using GitHub App token
   - Applies `internal` label for org members
   - Applies `external` label for outside contributors
   - `external` label triggers downstream workflows (e.g., `require_issue_link.yml`)
   - Contributor tier labels determined by GitHub org role

2. **File-Based Labels** (skipped on `edited`)
   - Maps changed files to labels via configuration in `.github/scripts/pr-labeler-config.json`
   - Examples: `libs/partners/openai` → `partner: openai`, `docs/` → `area: documentation`
   - Supports both exact path matching and directory prefixes

3. **Size Labels** (skipped on `edited`)
   - Computes total changed lines (additions + deletions)
   - Assigns mutually exclusive size labels:
     - `size: XS` (≤10 lines)
     - `size: S` (11–50 lines)
     - `size: M` (51–250 lines)
     - `size: L` (251–500 lines)
     - `size: XL` (500+ lines)
   - Removes old size label when size changes

4. **Title-Based Labels** (on all events)
   - Parses PR title for type keywords: `fix:`, `feat:`, `docs:`, `chore:`, `refactor:`, etc.
   - Applies corresponding type labels (e.g., `type: feature`, `type: bug`, `type: documentation`)
   - Removes stale type labels when title changes

### Label Concurrency

Uses concurrency group per PR number with separate handling:
- `opened` events use a dedicated concurrency key to prevent losing tier labels (full serialization)
- Other events (`synchronized`, `reopened`, `edited`) allow cancellation

---

## PR Requirements and Conventions

### Pull Request Checklist

All PRs must follow these requirements:

1. **Title Format:** Conventional Commits 1.0.0
   - Format: `<type>[optional scope]: <description>`
   - Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`, `release`, `hotfix`
   - Allowed scopes: `core`, `langchain`, `langchain-classic`, `model-profiles`, `standard-tests`, `text-splitters`, docs, all partner names (`anthropic`, `openai`, `fireworks`, etc.), and infrastructure keywords (`infra`, `deps`, `partners`)
   - Breaking changes: Append `!` after type/scope (e.g., `feat!: drop Python 3.10 support` → MAJOR version bump)
   - Examples:
     - `feat(core): add multi-tenant support` → MINOR
     - `fix(openai): resolve token counting error` → PATCH
     - `docs: update API examples`
     - `chore(deps): update dependencies`

2. **Issue Linkage**
   - External PRs must include `Fixes #issue-number` or `Fixes #discussion-number` at the top
   - Auto-closes linked issue on merge
   - All external PRs require prior maintainer approval (assigned to issue)

3. **Code Quality Checks**
   - Run `make format && make lint && make test` from modified package directory
   - CI will not pass without these passing locally
   - Pre-commit hooks enforce formatting and basic validation

4. **Description Guidelines**
   - Write 1–2 sentences: who benefits, what problem, how it's solved
   - Include release note if net-new feature or behavior-changing bugfix
   - Describe breaking changes if applicable
   - Note any dependencies on other PRs (`Depends on #PR_NUMBER`)

5. **Scope Restrictions**
   - PRs should touch only one package unless absolutely necessary
   - Do not update `uv.lock` or add dependencies to `pyproject.toml` without maintainer approval
   - Each partner package is independently versioned; changes must be isolated

---

## Pre-Commit Hooks

### Workflow: `.pre-commit-config.yaml`

Local validation before commit using pre-commit framework:

1. **Standard Hooks** (repo: `pre-commit-hooks`)
   - Prevent direct commits to `master` branch
   - Validate YAML syntax
   - Validate TOML syntax
   - Ensure files end with newline
   - Remove trailing whitespace

2. **Text Normalization** (repo: `texthooks`)
   - Replace curly quotes with straight quotes
   - Replace non-breaking spaces with regular spaces

3. **Per-Package Formatting and Linting** (local hooks)
   - Each package gets dedicated hook: `make -C libs/{package} format lint`
   - Automatically runs on files matching package path patterns
   - Examples:
     - `libs/core/` changes → `make -C libs/core format lint`
     - `libs/partners/anthropic/` changes → `make -C libs/partners/anthropic format lint`

Install hooks locally: `pre-commit install`

---

## Scheduled Integration Tests

### Workflow: `integration_tests.yml`

Runs daily with live API credentials to catch breaking changes in external dependencies.

**Trigger:** Daily at 1:00 PM UTC, manual dispatch from UI

**Default Libraries** (daily run):
- `libs/partners/openai`
- `libs/partners/anthropic`
- `libs/partners/fireworks`
- `libs/partners/groq`
- `libs/partners/mistralai`
- `libs/partners/xai`
- `libs/partners/google-vertexai`
- `libs/partners/google-genai`
- `libs/partners/aws`

**Dispatch Inputs:**
- **working-directory**: Select single library or `all` (default)
- **exclude**: Comma-separated short names to exclude from `all` run
- **python-version-override**: Override default Python 3.11, 3.14 matrix
- **working-directory-override**: Manual path override

**Matrix Test Execution:**
- Each library × Python version combination runs in parallel
- Installs package with test and integration test dependencies
- Executes `make integration_tests` with live API keys from GitHub secrets
- Runs only on main repository (fork runs skip scheduled execution)

---

## Release Workflow: `_release.yml`

Publishes LangChain packages to PyPI with comprehensive safety gates. Manually triggered via GitHub UI.

### Release Workflow Structure

```
build (validate version, build wheel)
  ↓
release-notes (generate changelog from git log)
  ↓
pre-release-checks (run tests on built wheel)
  ├── test-pypi-publish (publish to test.pypi.org)
  │
  ├── test-prior-published-packages-against-new-core (libs/core only: test with anthropic, openai partners)
  │
  └── test-dependents (libs/core & langchain_v1 only: test external packages like deepagents)
  
  publish (to PyPI)
  ↓
  mark-release (create GitHub tag and release)
```

### Release Inputs

Manual workflow dispatch accepts:

1. **working-directory** (required)
   - Dropdown list of all packages: `core`, `langchain`, `langchain_v1`, `text-splitters`, `standard-tests`, `model-profiles`, `anthropic`, `openai`, etc.
   - Resolves to full path: `libs/{name}` or `libs/partners/{name}`
   - Special mappings: `langchain` → `langchain-classic`, `langchain_v1` → `langchain`, `standard-tests` → `langchain-tests`

2. **working-directory-override** (optional)
   - Manual full path (e.g., `libs/partners/partner-xyz`) overrides dropdown

3. **release-version** (required)
   - New version number (e.g., `1.5.3`, `1.5.0a1`, `1.5.0.post1`)
   - Must match version in `pyproject.toml` for selected package
   - Format: PEP 440 (e.g., `MAJOR.MINOR.PATCH`, pre-releases like `1.5.0a1`, post-releases like `1.5.0.post1`)

4. **dangerous-nonmaster-release** (optional, default: false)
   - Set `true` to release from non-master branch (hotfix only)
   - Requires explicit intention and is flagged in job summary

5. **allow-prereleases** (optional, default: false)
   - Passes `--prerelease=allow` to dependency resolution
   - Use only when releasing prerelease version with prerelease transitive deps

6. **skip-prior-published-package-checks** (optional for core releases)
   - Skip backward-compat tests with specific partner: `none` (default), `anthropic`, `openai`, `all`

7. **release-notes** (optional)
   - Custom text prepended to auto-generated release notes

### Job: `build`

Validates package version and builds distributable wheel.

**Environment:** `Release` (approval-gated, isolated permissions)

**Steps:**
1. Check `pyproject.toml` version matches release input (or use input as override)
2. Query PyPI per-version endpoint to verify version doesn't already exist
   - HTTP 200 → version published, fail (no re-release)
   - HTTP 404 → version available, proceed
   - Any error → fail closed (assume version exists; prevents accidental re-publish)
3. Build distribution wheel and sdist using `uv build`
4. Compute SHA256 checksums for all artifacts
5. Upload artifacts for downstream jobs

**Outputs:**
- `pkg-name`: Package name from `pyproject.toml` (e.g., `langchain-core`)
- `version`: Release version
- `dist-sha256sums`: SHA256 checksums for all distribution files

### Job: `release-notes`

Generates changelog from git commit history.

**Steps:**
1. Validate git tag doesn't exist (prevents duplicate releases)
2. Determine previous tag:
   - For pre-releases (e.g., `1.5.0a1`): Look for base version (`1.5.0`) or any prior release
   - For regular releases: Compute from previous patch version or find latest chronologically
   - For first ever release: No previous tag, use repository root commit
3. Generate release body from git log: `git log PREV_TAG..HEAD -- {working-dir}`
4. Prepend optional custom release-notes input

**Output:** `release-body` for GitHub release

### Job: `pre-release-checks`

Validates package quality before PyPI publication.

**Key Feature:** Intentionally disables caching to catch missing dependencies.

**Steps:**
1. Install wheel from built artifact
2. Run `make tests` with unit test dependencies
3. Check for prerelease versions in dependency tree (fail if found unless this is a prerelease)
4. Run unit tests with minimum supported dependency versions (e.g., minimum Python, minimum Pydantic)
5. For partner packages: Import integration test dependencies and run `make integration_tests` with live API keys
6. Verify no uncommitted changes in working directory

### Job: `test-pypi-publish`

Publishes package to test.pypi.org to verify packaging and metadata.

**Features:**
- Uses `--skip-existing: true` to allow re-runs without failure
- Uses trusted publishing via OIDC (no PyPI token in secrets)
- Verifies artifact checksums match build job checksums
- Disables attestations (gh-action-pypi-publish v1.11.0 workaround)

### Job: `test-prior-published-packages-against-new-core`

**Only runs for `libs/core` releases**

Validates backward compatibility by testing the new unreleased core against previously published partner versions.

**Matrix:** `anthropic`, `openai`

**Steps:**
1. Fetch latest non-yanked published version of partner from PyPI
2. Verify git tag exists in repository for that version
3. Shallow-clone partner code at that published tag
4. Install new unreleased core wheel
5. Run unit and integration tests to ensure API compatibility

**Skip Option:** `skip-prior-published-package-checks=anthropic|openai|all` bypasses specific partners

### Job: `test-dependents`

**Only runs for `libs/core` and `libs/langchain_v1` releases**

Tests external packages that depend on core/langchain against the new release.

**Matrix:** Packages like `deepagents` from external repos; Python 3.11, 3.13

**Steps:**
1. Check out external package repository (e.g., `langchain-ai/deepagents`)
2. Install test dependencies
3. Override with new unreleased core/langchain wheel
4. Run `make test` to catch breaking API changes

### Job: `publish`

Publishes package to PyPI (production).

**Requirements:**
- All prior jobs must pass or skip (`test-dependents` and `test-prior-published-packages-against-new-core` skip for non-core)
- Trusted publishing via OIDC
- Verifies artifact checksums before publishing

### Job: `mark-release`

Creates GitHub tag and release.

**Steps:**
1. Create git tag: Format `{package-name}=={version}` (e.g., `langchain-core==1.8.6`)
2. Create GitHub release with:
   - Tag from step 1
   - Release body from `release-notes` job
   - Attached distribution files (.whl, .tar.gz)
   - `makeLatest=true` only for `langchain-core` releases
   - Commit SHA from release dispatch

---

## Versioning Strategy

### Per-Package Semantic Versioning

Each package is independently versioned using **Semantic Versioning 2.0.0** (MAJOR.MINOR.PATCH):

**Version Location:**
- Stored in `pyproject.toml` for each package: `version = "1.5.3"`
- Example paths:
  - `libs/core/pyproject.toml` → `langchain-core` version
  - `libs/langchain_v1/pyproject.toml` → `langchain` version
  - `libs/partners/openai/pyproject.toml` → `langchain-openai` version

**Version Bump Rules** (from Conventional Commits title):

| Conventional Commit Type | Version Bump | Example |
|--------------------------|--------------|---------|
| `feat(scope): ...` | MINOR | 1.5.0 → 1.6.0 |
| `fix(scope): ...` | PATCH | 1.5.0 → 1.5.1 |
| `feat!(scope): ...` or `feat(scope)!: ...` | MAJOR | 1.5.0 → 2.0.0 |
| Other types (`docs`, `chore`, `style`, etc.) | No version bump | —
| `hotfix(scope): ...` | PATCH (from non-master branch) | 1.5.1 → 1.5.2 |

### Hotfix Release Process

For critical patches from non-master branches:

1. Create hotfix branch from release tag (e.g., `hotfix/core-1.5.1`)
2. Create PR with title `hotfix(scope): description`
3. Trigger release workflow with:
   - **working-directory**: Target package
   - **release-version**: PATCH bump (e.g., `1.5.1` → `1.5.2`)
   - **dangerous-nonmaster-release**: `true` (flags the bypass)
4. After publish, **merge hotfix branch back to master** with PR title `chore: merge hotfix/core-1.5.2`

### Pre-Release Versions

Format: `MAJOR.MINOR.PATCHpreX` or `MAJOR.MINOR.PATCHrcX` (e.g., `1.5.0a1`, `1.5.0b2`, `1.5.0rc3`)

**Use cases:**
- Alpha releases: `1.5.0a1`, `1.5.0a2`, ...
- Beta releases: `1.5.0b1`, `1.5.0b2`, ...
- Release candidates: `1.5.0rc1`, `1.5.0rc2`, ...

**Rules:**
- Pre-release packages have restricted dependency resolution (only compatible releases)
- Release with `allow-prereleases=true` if any transitive dependencies are also pre-releases
- Pre-release `release-notes` job finds previous base version (e.g., `1.4.0`) or any prior version for changelog

### Post-Release Versions

Format: `MAJOR.MINOR.PATCH.postN` (e.g., `1.5.0.post1`)

**Use cases:** Re-publishing a release with metadata fixes (rare; usually reserved for packaging corrections)

---

## Lock File Management

### UV Lock Files

**Location:** Each package has `uv.lock` at repository root and per-package:
- `uv.lock` (root, monorepo-wide lock)
- `libs/core/uv.lock`
- `libs/langchain_v1/uv.lock`
- `libs/partners/openai/uv.lock`
- etc.

**Responsibility:**
- Maintained by `uv` command-line tool
- Tracks exact resolved versions of all dependencies and transitive deps
- Committed to git for reproducible CI/CD and local builds
- Updated when `pyproject.toml` dependencies change

**Workflow:**
1. Modify `pyproject.toml` (add/remove/update dependency constraints)
2. Run `uv sync` or `make format` (which runs uv sync)
3. Review `uv.lock` diff to verify no unexpected version changes
4. Commit both `pyproject.toml` and updated `uv.lock`

**CI Enforcement:**
- Release workflow checks PyPI version existence before build (no stale lock resolutions)
- Pre-release checks run with frozen lock (`UV_FROZEN=true`) to catch stale locks early

---

## Test Organization

### Unit Tests

**Location:** `tests/unit_tests/` per package

**Characteristics:**
- Fast execution (typically <30 seconds)
- No network calls or external API access
- Use mocked responses for any external dependencies
- Run via `make tests` or `pytest tests/unit_tests`

**CI Trigger:**
- Always runs on PR (if package changed)
- Part of pre-release checks before publish

**Example:** `libs/core/tests/unit_tests/test_message.py`

### Integration Tests

**Location:** `tests/integration_tests/` per package (especially partner packages)

**Characteristics:**
- Require live API credentials (OpenAI key, Anthropic key, etc.)
- Call real external APIs and expect real responses
- Run via `make integration_tests` with secrets from GitHub environment
- Slower execution (may take minutes)

**CI Trigger:**
- **PR CI:** Only for `libs/partners/openai` using VCR cassette playback (no real API calls)
- **Release:** Runs against partner packages in pre-release checks with live API keys
- **Scheduled:** Daily 1 PM UTC for all default partner libraries

**VCR Cassettes:** Pre-recorded HTTP interactions stored in `tests/integration_tests/cassettes/` to allow running integration tests without live credentials in playback-only mode

### Extended Tests

**Location:** Additional test suites with heavy dependencies (ML models, databases, etc.)

**Characteristics:**
- Defined per-package in `extended_testing_deps.txt`
- Run via `make extended_tests`
- Require additional dependencies beyond main test group

**CI Trigger:**
- Only on packages that explicitly define extended tests
- When `libs/core` changes (all packages depend on it, so extended tests ensure compatibility)
- When `.github/` infrastructure changes (conservative safety measure)

**Example:** Partner packages may have extended tests for specialized integrations

---

## GitHub Workflows Directory

### Complete Workflow Files

**Core CI:**
- `check_diffs.yml` — Primary PR CI with change detection and matrix generation
- `_lint.yml` — Reusable lint job
- `_test.yml` — Reusable unit test job
- `_test_pydantic.yml` — Reusable Pydantic version compatibility job
- `_compile_integration_test.yml` — Reusable integration test compile-check job
- `_test_vcr.yml` — Reusable VCR cassette playback job

**Release & Publishing:**
- `_release.yml` — Main release pipeline (build, test, publish to PyPI)
- `openwiki-update.yml` — Daily documentation generation and PR creation

**PR Automation:**
- `pr_lint.yml` — Validates PR title follows Conventional Commits
- `pr_labeler.yml` — Auto-applies labels based on contributor, files, size, title

**Scheduled Tasks:**
- `integration_tests.yml` — Daily integration tests with live APIs

---

## Troubleshooting

### Common CI Failures

#### "PyPI returned HTTP 404 checking version exists"
- **Cause:** Network issue or PyPI outage during release build
- **Fix:** Check PyPI status page; re-trigger release workflow

#### "PR title does not match Conventional Commits"
- **Cause:** Title format doesn't match allowed types/scopes
- **Fix:** Edit PR title to match: `type(scope): description` (e.g., `fix(core): resolve token issue`)

#### "Pre-release dependency detected"
- **Cause:** Package depends on a pre-release version without `allow-prereleases=true`
- **Fix:** Either remove pre-release deps or trigger release with `allow-prereleases=true`

#### "Downloaded dist does not match checksums"
- **Cause:** Artifact corrupted during upload/download
- **Fix:** Re-trigger release workflow; artifacts are regenerated

#### "Previous tag not found"
- **Cause:** Release notes job can't find prior version tag
- **Fix:** Manually verify tag exists: `git tag | grep "package-name=="`; create if missing

#### Flaky Integration Tests
- **Cause:** Stale VCR cassettes, timeout issues, or API rate limits
- **Fix:** 
  - For VCR cassettes: Delete cassette file and re-record with live API
  - For timeouts: Increase test timeout in relevant job
  - For rate limits: Stagger test runs or use test accounts with higher limits

---

## Related Pages

- [Dev Commands](./dev-commands.md) — Local equivalents to CI commands (`make test`, `make lint`, etc.)
- [Unit Tests](../testing/unit-tests.md) — Test structure and organization
- [Integration Tests](../testing/integration-tests.md) — Live API testing and VCR cassettes
