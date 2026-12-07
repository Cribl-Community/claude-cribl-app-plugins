# app-creation

This plugin provides a structured workflow for authoring Cribl Apps. It guides you from problem definition through app brief generation, supporting validation at each step to ensure your app is well-scoped and ready for implementation.

The workflow is **iterative and living** — you can update your definition at any time, and the plugin will incrementally update your brief and implementation.

---

## Quick Start

### What is this plugin?

The `app-creation` plugin supports a three-phase workflow for Cribl app development:

- **Phase 1 — Problem Definition:** Use `/app-questions` to define what problem your app solves, who uses it, and the key workflows it supports. Answers are saved to `APP_DEFINITION.md`. On subsequent runs, `/app-questions` provides an interactive editor to add/edit/delete workflows, data requirements, scope items, and more.
- **Phase 2 — Brief Generation & Validation:** Use `/app-brief` to generate a comprehensive implementation brief (`APP_BRIEF.md`) from your definition. On subsequent runs, `/app-brief` intelligently detects changes to `APP_DEFINITION.md` and updates the brief incrementally, preserving elaborations and implementation details. Use `/app-validate` to validate it against quality gates (scope, clarity, completeness) before implementation.
- **Phase 3 — Implementation:** Use `/app-implement` to incrementally implement app changes based on your `APP_BRIEF.md`. The skill compares against prior executions and only implements the delta.
- **Review:** Use `/review-pr` to check whether a pull request on your app is safe to merge. It scores security, performance, consistency, code quality and breaking changes, and gives a 0–100 merge confidence score.


### Before you start

- **Scaffold an app first.** Create a new app in Cribl (Apps > Create App) and copy the starter code to your local machine.
- **Run in the app directory.** All skills operate on the current working directory — `cd` into your app folder before invoking commands. Run `npm run dev` to launch the app.
- **Launch Preview** - Launch the preview in Cribl so you can test out the app after it is built.

### Walk-through: Creating a new app from scratch

```
$ cd ./apps/my-app-name
$ npm run dev
$ open another terminal in the same folder

# Phase 1: Define the problem
$ /app-questions
  # Answer questions about the app's problem, workflows, and scope.
  # Answers are saved to APP_DEFINITION.md.

# Phase 2: Generate and validate the brief
$ /app-brief
  # Generates APP_BRIEF.md (comprehensive, editable implementation brief).
  # Review and edit as needed.

$ /app-validate
  # Validates the brief against quality gates.
  # If validation fails, fix the brief and re-run.

# Phase 3: Implement
$ /app-implement
  # Implements the app based on APP_BRIEF.md.
  # Run again to implement subsequent changes.

$ /app-implement --dry-run
  # Preview what will be implemented without making changes.
```

### Walk-through: Adding a new feature to an existing app

```
$ /app-questions
  # An interactive menu appears (since APP_DEFINITION.md exists).
  # Choose "Manage Workflows" or other sections to add/edit/delete.
  # Changes are saved incrementally to APP_DEFINITION.md.

$ /app-brief
  # Detects changes to APP_DEFINITION.md.
  # Updates APP_BRIEF.md incrementally, preserving existing elaborations.
  # Review the updated sections.

$ /app-implement
  # Implements only the delta (new workflow, updated components, etc).
```

### Reviewing a pull request

```
$ /review-pr https://github.com/<owner>/<repo>/pull/3 [local repo path]
$ /review-pr owner/repo#12     # uses cwd if it's that repo, otherwise clones to a temp dir
$ /review-pr 12                # PR on the current directory's origin repo
```

What it does:

1. Collects the PR's details and diff, and counts changed lines as code, docs/config, or generated files.
2. Checks out the PR in a temporary git worktree and learns the repo's conventions (`CLAUDE.md`, `README.md`, `package.json`, similar existing code).
3. Runs whatever install, typecheck, lint, test, build and `npm audit` steps the repo has, and only counts failures the PR introduced.
4. Runs five reviewers in parallel (security, performance, consistency, quality, breaking changes), then checks every blocker and major finding against the code itself before it counts.
5. Scores the PR, writes the report, and asks whether to post it as a new PR comment or update its earlier one.

Requires the `gh` CLI, logged in (`gh auth status`). The review runs in a temporary git worktree, so your checkout is never modified. Reports are saved to `~/.claude/pr-reviews/`. The skill only ever *comments* on PRs — it never approves, merges or pushes. Customize the scoring in `skills/review-pr/rubric.md`, the report layout in `report-template.md`, and platform facts (e.g. KV encryption) in `platform-notes.md`.

### Where files land

```
[app-folder]/
  APP_DEFINITION.md        # Problem, workflows, scope (Phase 1)
  APP_BRIEF.md             # Implementation brief (Phase 2)
  /executions/             # Archived APP_BRIEF snapshots (Phase 3)
    APP_BRIEF_[timestamp].md
    APP_BRIEF_[timestamp].md
  ... (starter app code)
```

## Skills

| Skill | Phase | Description |
|-------|-------|-------------|
| `app-questions` | 1 | Define the problem, workflows, and scope of your app via guided Q&A. On subsequent runs, provides an interactive editor to add/edit/delete workflows, data requirements, and scope items. |
| `app-brief` | 2 | Generate an implementation brief from `APP_DEFINITION.md`. On subsequent runs, intelligently updates the brief based on changes to the definition while preserving elaborations. |
| `app-validate` | 2 | Validate the brief against quality gates (scope, clarity, completeness) |
| `app-implement` | 3 | Implement app changes incrementally based on `APP_BRIEF.md`. Compares against prior executions and implements only the delta. |
| `review-pr` | Review | Review a GitHub PR on your app and decide whether it is safe to merge. Scores security, performance, consistency, code quality and breaking changes, gives a 0–100 merge confidence score, saves a report and (after you confirm) posts it as a PR comment. |

## FAQ / Gotchas

**"Do I have to answer all 7 phases on the first run?"**
Yes. Each phase gathers essential context. Skip one and your brief will have gaps. The skill enforces this on first run.

**"Can I edit `APP_DEFINITION.md` directly?"**
Yes, absolutely. You can edit the file manually or use `/app-questions` — both work. Direct edits are faster for tweaks; `/app-questions` provides structured guidance and interactive menus for complex changes.

**"How do I add a new workflow to an existing app?"**
Run `/app-questions`, which will enter Edit Mode. Select "Manage Workflows" > "Add", and describe the new workflow. The changes are saved to `APP_DEFINITION.md`. Then run `/app-brief` to update the brief, and `/app-implement` to implement it.

**"What happens when I re-run `/app-brief` after updating the definition?"**
The skill detects changes to `APP_DEFINITION.md` and intelligently updates `APP_BRIEF.md`. New workflows are added, modified sections are updated, and existing elaborations are preserved. No content is lost.

**"What if my app is super simple?"**
Even simple apps benefit from explicit scope definition. You may find that "simple" clarifies into "has 3 workflows" or "no external integrations" — both valuable. Answer honestly and briefly.

**"Do I need to validate before handing off?"**
Yes. `/app-validate` catches gaps and ambiguities that will bite you during implementation. A few minutes validating now saves hours debugging later.

**"What does `/app-implement` do?"**
It reads your `APP_BRIEF.md`, compares it to the last execution snapshot (in `/executions`), and implements only the delta. Run it as many times as you like — each time it only touches what changed. 

**"Can I use `/app-implement --dry-run` to preview changes?"**
Yes. Dry-run shows you exactly what will be implemented without making changes.

**"Can the skills open a PR or commit?"**
No. You manage git — the skills only produce local files (`/review-pr` can post a PR comment, but only after you confirm). Run `git add` and `git commit` yourself.

**"Where do `/review-pr` reports go, and does it change my repo?"**
Reports are saved to `~/.claude/pr-reviews/<repo>-pr-<n>-<date>.md`. The review reads the PR from a temporary worktree, which is removed afterwards, so your branch and working tree are never touched. Findings it could not confirm are marked _(unverified)_ and don't lower the score. Bugs that already existed on the base branch are listed separately and aren't scored.

**"Is the workflow iterative?"**
Yes, completely. Define the problem, generate a brief, validate, implement. Then add a new workflow, update the brief, implement again. The entire system is designed to support iteration.

---

## Sample Files

This repository includes example documents to illustrate the plugin workflow:

- **[APP_DEFINITION.md](./samples/APP_DEFINITION.md)** — Example problem definition from Phase 1 (`/app-questions`)
- **[APP_BRIEF.md](./samples/APP_BRIEF.md)** — Example implementation brief from Phase 2 (`/app-brief`)

Use these as references to understand the expected structure and detail level for your own app documentation.

You can copy them into an app folder and run `/app-implement` to try it out.

---

## Resources

- **Cribl Apps Docs:** https://docs.cribl.io/apps/
- **Builder Guide:** https://docs.cribl.io/apps/builder-guide/
- **GitHub Examples:** https://github.com/criblapps and https://github.com/Cribl-Community
