---
name: resolve-github-issue
description: Automates resolving GitHub issues. Reads issue context, checks out a branch, implements the code fix, and opens a PR that auto-closes the issue.
---

# Resolve GitHub Issue

This skill automates the end-to-end workflow of resolving a GitHub issue by writing the code and opening a linked pull request.

## When to use
Use this skill when the user asks to "resolve an issue", "fix issue #123", or provides a GitHub issue link and asks to implement a fix.

## Workflow Instructions

1. **Read Repository Contributing Guidelines & PR Templates**
   - Before branching, committing, or opening a PR, check for and read `CONTRIBUTING.md` (as well as `.github/CONTRIBUTING.md` or `docs/CONTRIBUTING.md` if present) and `.github/pull_request_template.md` (or `.github/PULL_REQUEST_TEMPLATE/`).
   - Treat the repository's documented conventions (branch naming, commit message format, PR title format, PR body sections/template, local CI/test commands, and formatting rules such as avoiding `- [ ]` checkboxes if specified) as the **primary source of truth** over generic defaults in this skill.

2. **Understand the Issue**
   - Gather context about the issue. Use MCP tools from `github-issues` (if available) or the standard `gh` CLI to read the issue title, body, and comments.
   - Example command: `gh issue view <issue_id> --json title,body,comments`

3. **Branching Strategy**
   - Checkout a new branch from `main` or the primary branch. Follow the repo's branch naming convention if documented in `CONTRIBUTING.md`; otherwise name it based on the issue number and a brief title.
   - Command: `git checkout -b fix/issue-<issue_id>-<short_description>`

4. **Implementation & Testing**
   - Formulate an implementation plan based on the issue requirements.
   - Modify the codebase to resolve the issue.
   - Run the repository's documented test, lint, and verification commands (from `CONTRIBUTING.md`, `.github/workflows/*.yml`, `mise.toml`, `Makefile`, or `sort-pr-changes/references/local-ci-verification.md`).
   - **Crucial**: Make isolated, atomic commits (e.g., following `atomic-committing` best practices and the repo's commit message conventions).

5. **Pull Request Creation & Push Verification**
   - Resolve `<push_remote>` from `git remote -v` (use `fork` for fork-based workflows where `origin` is upstream, otherwise `origin`), and push the branch: `git push -u <push_remote> <branch_name>`
   - Format the PR title and full PR description according to `.github/pull_request_template.md` and `CONTRIBUTING.md` first (only fall back to a generic `Resolves #<issue_id>` + Summary/Technical Approach layout if the repository has no PR template or contributing guide).
   - Write the full PR description to a temporary Markdown file (e.g., `pr_body.md` in your artifact/scratch directory) and open the Pull Request using `gh pr create --body-file <path_to_pr_body.md>` (or the appropriate MCP tool).
   - **Mandatory Post-Push Verification**: Confirm `git rev-parse HEAD` matches `gh pr view <PR_NUMBER> --json commits --jq '.commits[-1].oid'` and `git status -sb` shows no unpushed commits.
   - **Important**:
     - Put the **entire** PR description (issue link like `Closes #<issue_id>` / `Resolves #<issue_id>`, summary, key changes, and verification evidence) **directly in the PR body** so GitHub renders one unified PR description instead of splitting it into a bare `Resolves #...` box and a separate comment.
     - **Never pass multiline Markdown inline with `--body "..."`** on Windows PowerShell (it can truncate at newlines or unescaped characters). Always use `--body-file` for `gh pr create` and `gh pr comment`.

6. **Follow-Up Reviewer Comments (Only When Needed)**
   - Only post a separate `gh pr comment` if an additional follow-up note is needed after creation, and always pass `--body-file` for any multiline comment.

7. **Final Review**
   - Provide the user with the link to the opened Pull Request.
   - Summarize what was changed and ask the user if they'd like to review it locally.
