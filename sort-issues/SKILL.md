---
name: sort-issues
description: Autonomous issue resolver agent. Triages and resolves one or multiple GitHub issues (e.g. #24, #48, #47) using GitHub CLI and the /resolve-github-issue workflow under /goal autonomous execution.
---

# Sort Issues Agent (`sort-issues`)

Autonomous agent workflow to inspect, prioritize, and resolve targeted GitHub issues using the GitHub CLI (`gh`) and `/resolve-github-issue`.

## Key Directives
- **Autonomous Execution**: Runs under `/goal` mode until all targeted issues are addressed, verified with tests, and submitted as PRs.
- **Workflow Re-use**: Applies `/resolve-github-issue` procedures for each issue `'x'` (e.g. #24, #48, #47).
- **Atomic Commits**: Preserves clean git history with isolated commits per file modification.

## Workflow

### 0. Repository Contributing Guide & Template Check
Before creating branches, committing, or opening PRs:
- Read `CONTRIBUTING.md` (and `.github/CONTRIBUTING.md` or `docs/CONTRIBUTING.md` if present) and `.github/pull_request_template.md` (or `.github/PULL_REQUEST_TEMPLATE/`).
- Follow the repository's documented conventions for commit messages, local CI/test commands, PR titles, and PR body structure (including rules like avoiding `- [ ]` checkboxes if specified) as the **primary source of truth**. Fall back to the generic format below only when the repo defines none.

### 1. Issue Inspection (`gh` CLI)
For each target issue number `'x'`:
- View issue metadata, requirements, and comments:
  ```powershell
  gh issue view <issue_number> --json number,title,body,labels,assignees,comments
  ```
- Establish priority order if multiple issues are specified (e.g., bug fixes or blocking dependencies first).

### 2. Systematic Resolution Loop
For each issue `'x'`:
1. **Branch Checkout**:
   ```powershell
   git checkout -b fix/issue-<issue_number>-<slug>
   ```
2. **Implementation & Tests**:
   - Apply code changes to satisfy the issue requirements.
   - Run the repository's actual test, build, and lint checks (from `CONTRIBUTING.md`, `.github/workflows/*.yml`, `mise.toml`, `Makefile`, or `sort-pr-changes/references/local-ci-verification.md`) to ensure no regressions.
3. **Atomic Commits**:
   - Stage and commit changes atomically:
     ```powershell
     git commit -m "fix(<scope>): resolve issue #<issue_number> description"
     ```
4. **Push, Pull Request & SHA Verification**:
   - Resolve `<push_remote>` from `git remote -v` (use `fork` for fork-based workflows where `origin` is upstream, otherwise `origin`) and push the branch:
     ```powershell
     git push -u <push_remote> fix/issue-<issue_number>-<slug>
     ```
   - Write the full PR description following `.github/pull_request_template.md` and `CONTRIBUTING.md` (falling back to `Resolves #<issue_number>`, issue context, what the PR solves, and technical summary if no template exists) to a temporary Markdown file (e.g., `pr_body.md` in scratch) and create the PR using `--body-file` so the description is unified in one box and never truncated by PowerShell multiline quoting:
     ```powershell
     gh pr create --title "<type>(<scope>): <short description>" --body-file <path_to_pr_body.md>
     ```
   - **Mandatory Post-Push Verification**: Confirm `git rev-parse HEAD` matches `gh pr view --json commits --jq '.commits[-1].oid'` and `git status -sb` shows no unpushed commits.
   - Do **not** split `Resolves #<issue_number>` / `Closes #<issue_number>` and the summary across `gh pr create` and a separate `gh pr comment`, and never pass multiline Markdown inline via `--body "..."`.

### 3. Verification & Checklist Update
- Confirm PR creation and link.
- Track completed issues in a Markdown checklist.
- Return to base branch before resolving the next issue in the queue.
