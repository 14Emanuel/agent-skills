---
name: sort-pr-changes
description: Automates inspecting GitHub PRs for newly requested changes after the last push, creating implementation plans and atomic tasklists, executing fixes with atomic commits, running local CI, resolving PR threads, pushing to production, and generating plain-language walkthroughs.
---

# Sort PR Changes (`sort-pr-changes`)

Automated workflow for identifying post-push PR review changes via GitHub CLI, planning atomic fixes, running local CI, resolving review threads, pushing verified changes, and producing a plain-language walkthrough artifact.

## Core Workflow Steps

1. **Conflict, Remote & Sync Audit**
   - Fetch remote changes (`git fetch origin`) and verify mergeability against the PR's target branch (`baseRefName`, e.g. `main`/`dev`).
   - Resolve the PR's upstream `{owner}/{repo}` from `gh pr view <PR_NUMBER> --json url` and the branch's push remote (`@{u}` or the remote matching `headRepositoryOwner` in `git remote -v`, e.g. `fork` vs `origin`).
   - Rebase or resolve base branch conflicts before starting PR fixes.

2. **Post-Push Review Change Inspection (`gh pr` & `gh api`)**
   - Retrieve latest commit/push timestamp:
     `gh pr view <PR_NUMBER> --json commits --jq '.commits[-1].committedDate'`
   - Extract review comments and feedback submitted *after* the last push timestamp.

3. **Automated Triage Matrix**
   - Classify feedback into 4 tiers:
     - **Tier 1: Actionable Code/Doc Fixes** (Added to task checklist)
     - **Tier 2: Nitpicks / Refactors** (Addressed inline)
     - **Tier 3: Clarifications / Questions** (Answered via PR thread)
     - **Tier 4: Out-of-Scope Requests** (Logged & deferred)

4. **Implementation Plan & Checklist Creation**
   - Generate `implementation_plan.md` with structured tasks, target files, and reviewer tags.
   - Attach `/atomic-committing` rules (1 file modification = 1 isolated commit).

5. **Atomic Task Execution & Subagent Delegation**
   - For simple tasks: Execute directly with atomic commits (`git commit -m "fix(<scope>): <msg>"`).
   - For complex tasks: Dispatch parallel `self` subagents while tracking progress on the master checklist.
   - Iteratively check off tasks and log 7-character commit SHAs in the tasklist.

6. **Local CI Verification Gate (Repo-Adaptive)**
   - Inspect `.github/workflows/*.yml`, `mise.toml`, `Makefile`, `go.mod`, `package.json`, or `pyproject.toml` to run the repository's actual build, lint, and test commands (see `references/local-ci-verification.md`).
   - Stop and resolve any failures locally. Zero failing tests allowed before pushing.

7. **Remote Push, SHA Verification & Thread Resolution**
   - Push verified atomic commits to the resolved PR head remote (e.g., `fork` for fork-based PRs, or `origin`):
     `git push <push_remote> <branch_name>`
   - **Mandatory Post-Push Verification**: Confirm local `git rev-parse HEAD` matches `gh pr view <PR_NUMBER> --json commits --jq '.commits[-1].oid'` and `git status -sb` shows no unpushed commits.
   - Reply to and resolve inline PR review threads via `gh api` (or `gh pr comment` for PR-level reviews) citing exact commit SHAs.

8. **Plain-Language Walkthrough Artifact**
   - Generate `walkthrough.md` summarizing what the reviewers requested in clear, human-understandable terms, followed by the commit resolution table, test results, and push status.

## Recommended Tools & Slash Commands

- Recommend `/goal` when initiating multi-task PR resolution for autonomous end-to-end completion.
- Reference `atomic-committing` skill for commit standards.

## Detailed References

- `references/pr-inspection-workflow.md`: GH CLI queries, thread resolution, and comment replies.
- `references/atomic-tasklist-template.md`: Checklist format & atomic commit SHA logging.
- `references/local-ci-verification.md`: CI commands, push protocol, and plain-language walkthrough layout.
- `references/subagent-delegation-and-triage.md`: Triage matrix & parallel subagent dispatch guidelines.
