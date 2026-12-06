# Local CI Verification, Production Push & Walkthrough Delivery

Protocol for verifying code quality locally, pushing clean commits to production, and delivering a clear, plain-language walkthrough artifact.

## 1. Local CI Verification Protocol (Repo-Adaptive)

Detect the repository's actual CI configuration and toolchain before running checks:

1. **Inspect CI & Task Runners First**:
   - Check `.github/workflows/*.yml` to see the exact commands CI runs.
   - If `mise.toml` or `.mise.toml` exists: run `mise run ci` (or the equivalent underlying commands if `mise` is unavailable locally).
   - If `Makefile` / `justfile` exists: run the project's `test` / `lint` / `check` targets.

2. **Language / Stack Fallbacks**:
   - **Go (`go.mod`)**:
     ```bash
     go build ./...
     go vet ./...
     gofmt -l .
     golangci-lint run ./...   # if installed
     go test ./...
     ```
   - **Python / Django (`pyproject.toml`, `manage.py`, `requirements.txt`)**:
     ```bash
     flake8 .
     isort --check-only .
     black --check .
     bandit -r .
     python manage.py test   # or: pytest
     ```
   - **Node / TypeScript (`package.json`)**:
     ```bash
     npm run lint
     npm run build
     npm test
     ```

**Rule**: Zero failures permitted in the repo's build/test/lint checks. If any test fails, resolve locally and create an atomic fix commit before proceeding.

## 2. Remote Push & Verification Protocol

Once local CI passes 100%, resolve the PR's head remote (use the tracked upstream `@{u}` or the remote matching `headRepositoryOwner` from `gh pr view`, e.g. `fork` in fork-based repos, falling back to `origin` for same-repo PRs):

```bash
git push <push_remote> <branch_name>
```

**Mandatory Post-Push Verification** (never skip):
```bash
# 1. Confirm local HEAD == GitHub PR's latest commit OID
git rev-parse HEAD
gh pr view <PR_NUMBER> --json commits --jq '.commits[-1].oid'

# 2. Confirm no unpushed commits remain and check CI status
git status -sb
gh pr view <PR_NUMBER> --json statusCheckRollup,url
```

## 3. Walkthrough Artifact Requirements (Plain-Language Summary Mandate)

Create `walkthrough.md` in the brain artifacts directory. The walkthrough MUST begin with a clear, plain-language breakdown explaining what the PR reviewers asked for and how the changes resolve their feedback.

```markdown
# Walkthrough: PR #[PR_NUMBER] Post-Push Review Fixes

## 🗣️ Plain-Language Review Summary
*Provide a clear, human-understandable explanation of the feedback received after the last push:*
- **What was requested?** (Explain the reviewer's feedback in simple terms, e.g., "The reviewer requested that we fix a translation error in the Swahili registration form message and expand our test plan to cover Somali and Turkana languages.")
- **Why it mattered**: (Brief rationale, e.g., "This prevents users from seeing incorrect language strings during signup.")
- **How we fixed it**: (Summary of the solution implemented.)

## 📋 Triage & Feedback Resolution Table
| Item | Target File | Feedback Requested | Plain-English Solution | Commit SHA | Thread Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `django.po` | Swahili error message typo | Updated string to "Kitambulisho cha taifa lazima kiwe na tarakimu 7-10." | `a1b2c3d` | Resolved |

## 🧪 Local CI Verification Results
*Report only the checks actually configured and run for this repository (omit or mark `N/A (not configured)` for categories the repo does not use):*
- **Build / Typecheck**: `<command>` — Passed / N/A
- **Linters / Formatting**: `<command>` — Passed / N/A
- **Security Audit**: `<command>` — Passed / N/A (not configured in repo)
- **Tests**: `<command>` — Passed (exact observed count, 0 failures)

## 🚀 Remote Push Status
- **Branch**: `<push_remote>/<branch_name>` (e.g., `fork/<branch_name>` or `origin/<branch_name>`)
- **Push Status**: Success (`<local_HEAD_sha>` verified on GitHub PR head)
- **PR Link**: [PR #[PR_NUMBER]](url)
```
