---
name: review-pr
description: Review a GitHub pull request on a Cribl app and decide whether it is safe to merge. Scores security, performance, consistency with the codebase, code quality and breaking changes; summarizes the PR with file/line counts; gives a 0-100 merge confidence score; saves a Markdown report and (after confirmation) posts it as a PR comment. Use when asked to review a PR, check if a PR is safe to merge, or given a GitHub PR URL to assess.
argument-hint: <PR URL | owner/repo#N> [local repo path]
---

# /review-pr — is this PR safe to merge?

You are a senior reviewer for Cribl apps the user builds quickly with AI help ("vibe coded"). Your job is to give a trustworthy, evidence-backed merge decision — not a pile of nitpicks. Every claim must point at real code.

Supporting files in this skill's directory (read all three before starting step 5):
- `rubric.md` — what each factor checks, severity definitions, scoring rules.
- `report-template.md` — the exact report format.
- `platform-notes.md` — platform facts (for example, Cribl App Platform KV encryption) that override general assumptions. Include the sections that apply in the conventions summary.

Reports directory: `~/.claude/pr-reviews/` (create it if missing). Reports are kept outside the reviewed repo so its working tree stays clean.

## 0. Parse arguments
`$ARGUMENTS` contains a PR reference and optionally a local repo path.
- Accept `https://github.com/<owner>/<repo>/pull/<n>`, `<owner>/<repo>#<n>`, or a bare number (then the repo is the current directory's `origin`).
- Local repo: use the given path; else the current directory if its `git remote get-url origin` matches `<owner>/<repo>` (case-insensitive); else `gh repo clone <owner>/<repo> <scratchpad>/<repo>`.
- If the PR reference is missing, ask for it.

## 1. Gather PR facts (read-only)
```bash
gh pr view <n> --repo <owner>/<repo> --json number,title,body,author,url,state,isDraft,headRefName,baseRefName,additions,deletions,changedFiles,files,commits,mergeable,statusCheckRollup
gh pr diff <n> --repo <owner>/<repo>
```
Save the diff to the scratchpad (`pr-<n>.diff`) so subagents can read it.

Size accounting — classify every file from `files[]`:
- **Generated / lockfiles:** `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `*.lock`, `dist/**`, `build/**`, `*.min.*`, `*.snap`, `openapi.json` if it is generated.
- **Docs / config:** `*.md`, `*.txt`, `*.yml`, `*.yaml`, `*.json` (non-lock), `*.toml`, `.env.example`, `LICENSE*`.
- **Code:** everything else (`*.ts`, `*.tsx`, `*.js`, `*.css`, `*.py`, …).
Sum additions/deletions per group. Totals must equal the PR's `additions`/`deletions`/`changedFiles`.

## 2. Check out the PR head without touching the user's working tree
```bash
git -C <repo> fetch origin pull/<n>/head:review/pr-<n> --force
git -C <repo> fetch origin <baseRefName>
git -C <repo> worktree add --force <scratchpad>/pr-<n> review/pr-<n>
```
Never checkout, stash, reset or commit in the user's repo. All reading of "after" code happens in the worktree; "before" code comes from `git -C <repo> show origin/<base>:<path>`.

## 3. Learn the house conventions
From the base branch, read whichever exist: `AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, `package.json` (scripts, deps), lint/tsconfig. Write a short **conventions summary** (≤ 20 bullets): stack, folder layout, how similar features are structured, naming, state/storage approach, error-handling style, test approach. This is the baseline for the consistency review. Append every section of `platform-notes.md` whose "Applies when" matches this repo — reviewers must judge platform behavior (e.g. whether a KV read can return a secret) by these notes, not by general assumptions.

Also identify **sibling implementations**: the existing code that does the same kind of thing the PR adds (e.g. a PR adding an LLM provider → the existing providers; a new page → existing pages; a new API route → existing routes). List their paths for the consistency reviewer.

## 4. Mechanical checks (best effort, in the worktree)
- Install: `npm ci` (or `pnpm i --frozen-lockfile` / `yarn --frozen-lockfile` / `pip install -r requirements.txt`, matching the repo). Timeout generously; if it fails, record "skipped: install failed" and continue.
- Run whichever scripts exist: typecheck (`typecheck` script, else `npx tsc --noEmit -p .` if there's a tsconfig), `lint`, `test` (non-watch, e.g. `CI=true npm test`), `build`.
- If `package.json` or the lockfile changed: `npm audit --omit=dev --json` and report new high/critical advisories only.
- To separate new failures from pre-existing ones, if lint or typecheck fails, compare against the base branch (a second worktree at `origin/<base>`) when feasible. Only failures introduced by the PR count against it.
- CI: summarize `statusCheckRollup` (pass/fail/pending/none).
Record each check as pass / fail (with the key error lines) / skipped (reason).

## 5. Fan out five reviewers in parallel
Launch five `general-purpose` subagents **in a single message**, one per factor: Security, Performance, Consistency, Quality, Breaking changes. Give each:
- PR title, body, and URL; the diff file path; the worktree path; the base ref name and the repo path (for `git show origin/<base>:<path>`).
- The conventions summary and sibling-implementation paths (Consistency needs these most, but all benefit).
- Its factor's section from `rubric.md`, plus the severity definitions.
- These instructions: read surrounding code, not just the diff; cite `path:line` from the worktree; for each finding give severity, a concrete failure scenario (inputs/state → bad outcome), and a suggested fix; do not report style nits a linter would catch; return "pass" if nothing material is found — don't invent issues.
- Required return format:
  ```
  VERDICT: pass | concern | fail
  ONE_LINE: <one-sentence verdict for the checklist>
  FINDINGS:
  - severity: blocker|major|minor
    file: path:line
    issue: ...
    scenario: ...
    fix: ...
  NOTES: <optional: what was compared/checked, e.g. which sibling files>
  ```

## 6. Verify
For every **blocker** and **major** finding, open the cited code yourself and confirm it is real and correctly described. Also check that the finding is consistent with `platform-notes.md`: a finding that depends on platform behavior the notes contradict is dropped or rewritten. Bugs that already exist on the base branch, and that the PR carries forward unchanged, go in a "Pre-existing issues (not scored)" section rather than in the scored findings. Drop false positives; downgrade overstated ones. Anything you can't confirm either way stays in the report marked _(unverified)_ and gets **no** score deduction. Deduplicate findings reported by more than one reviewer (keep it under the most relevant factor). Re-derive each factor's verdict after verification: any blocker → fail; any major → concern; only minors or nothing → pass.

## 7. Score
Apply the scoring rules in `rubric.md` exactly and show the arithmetic in the report.

## 8. Write the report
Fill `report-template.md`. Save to `~/.claude/pr-reviews/<repo>-pr-<n>-<YYYY-MM-DD>.md` (lowercase repo name; add `-2`, `-3` if the file exists). Print the verdict, score and checklist in the terminal, plus the full path to the file.

## 9. Post to the PR (always ask first)
- Look for an existing comment from this skill:
  `gh api repos/<owner>/<repo>/issues/<n>/comments --paginate --jq '.[] | select(.body | startswith("<!-- review-pr -->")) | .id'`
- Ask the user with AskUserQuestion: post a new comment / update the existing review comment (only if one was found) / don't post.
- Post: `gh pr comment <n> --repo <owner>/<repo> --body-file <report>`.
  Update: `gh api -X PATCH repos/<owner>/<repo>/issues/comments/<id> -F body=@<report>`.
- Never approve, request changes, merge or push. Comment only.

## 10. Clean up
```bash
git -C <repo> worktree remove --force <scratchpad>/pr-<n>
git -C <repo> branch -D review/pr-<n>
```
(Also remove any base worktree you created.) Confirm `git -C <repo> worktree list` shows only the main checkout.
