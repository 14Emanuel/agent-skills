# Micro-PR Scoping & Chronological Dependency Chaining

When breaking a feature or refactor into multiple GitHub issues for CI/CD-aligned repositories:

## 1. Micro-PR Scope (< 8 Files)
- Every issue must map 1-to-1 to a PR touching **strictly fewer than 8 files** (aim for 1–5 files).
- Split large tasks by layer or module (e.g., shared helper/adapter first, then consumers, then frontend).
- Include `## PR Size Constraint` (`Micro PR: <= N files (strictly < 8 files)`) and list target files in each issue body.

## 2. Chronological Dependency Alignment
- Map file overlaps and runtime dependencies *before* creating issues.
- **Sequential chain:** If Issue B extends a file created/modified in Issue A, Issue A **blocks** Issue B (`B` is `blocked_by` `A`).
- **Parallel tracks:** Keep disjoint layers (e.g., frontend vs. Python backend) unblocked from each other.
- **CI/CD `main` safety:** Each issue maps to a short-lived feature branch merged to `main` only after its blocking issues are closed.

## 3. Capture Numeric `id` & Wire Native `blocked_by`
Do not rely solely on prose like `Depends on #19`. Capture `id` (the numeric issue ID, **not** `number`) when creating issues, then link them with the REST API:

```powershell
# 1. Create issue and capture {number, id, html_url}
gh api repos/{owner}/{repo}/issues `
  -X POST `
  -f title="Concise actionable title (< 72 chars)" `
  -f 'labels[]=enhancement' `
  -f body="$body" `
  --jq '{number, id, html_url}'

# 2. Link downstream issue as blocked_by upstream numeric id
gh api repos/{owner}/{repo}/issues/{blocked_issue_number}/dependencies/blocked_by `
  -X POST `
  -F issue_id={blocking_issue_numeric_id}
```

Verify `"issue_dependencies_summary":{"blocked_by":...}` in the response so the native `Blocked` badge and `Blocked by` / `Is blocking` sidebar appear on GitHub.
