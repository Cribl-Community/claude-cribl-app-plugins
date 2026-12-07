# Review rubric

## Severity definitions
- **blocker** — merging would cause a security hole, data loss, a crash or broken core flow for existing users, or a breaking change with no migration. Must fix before merge.
- **major** — a real bug in the new feature, a meaningful perf regression, a clear departure from established patterns that will cost maintenance, or a breaking change with a partial or unclear migration. Should fix before merge.
- **minor** — worth fixing but safe to merge as-is (small duplication, missing edge-case handling with low impact, weak naming, missing tests for simple code).

Do not report pure style nits a linter/formatter would catch.

## Security
- Secrets: API keys, tokens or credentials hard-coded, committed, logged (`console.log`), put in URLs/query strings, or sent to the wrong host.
- Credential storage: where user-supplied keys live (localStorage/sessionStorage/cookies/server). Compare with how existing credentials are stored — a new provider storing keys *less* safely than existing ones is a finding; matching the existing approach is not (note it as context).
- Proxy / network config (e.g. `config/proxies.yml`, vite proxy, CORS): open proxies, wildcard targets, forwarding auth headers to unintended hosts, user-controlled target URLs (SSRF).
- Injection / XSS: `dangerouslySetInnerHTML`, rendering LLM or API output as HTML/markdown without sanitizing, `eval`/`new Function`, building shell/SQL/URLs from unsanitized input.
- New dependencies: unknown/abandoned packages, typosquat-looking names, install scripts, new high/critical `npm audit` advisories.
- AuthZ/AuthN changes, disabled TLS verification, permissive CSP.

## Performance
- Streaming: chunks accumulated inefficiently (O(n²) string concat per token re-rendering whole message), unbounded buffers, no backpressure.
- React: state updates per token causing full-tree re-renders, missing memoization in hot paths, effects without dependency arrays, effects that refetch in loops.
- Missing cancellation: no `AbortController` / cleanup on unmount or on new request; leaked intervals/listeners.
- Redundant or serialized network calls that could be cached or parallelized.
- Bundle size: large new dependencies imported into the client bundle.

## Consistency with the codebase
- Identify the sibling implementations (the existing code doing the same kind of thing) and compare point by point:
  - file/module placement and naming
  - config and settings shape (types, defaults, storage keys, validation)
  - request construction, auth headers, proxy routing
  - streaming/response parsing and error handling style (how errors surface to the user)
  - UI patterns (components, form controls, CSS conventions)
  - docs (README sections for the sibling features)
- Flag: the new thing done differently without reason; shared logic duplicated instead of reused; **and** unnecessary rewrites of working existing code beyond what the feature needs (scope creep raises risk).
- If the PR introduces a new abstraction (e.g. a shared provider layer), judge whether existing siblings were migrated onto it consistently or left half-in/half-out.
- Check project guidance (`AGENTS.md`/`CLAUDE.md`) and flag violations.

## Code quality
- Correctness bugs in new logic (off-by-one, wrong conditionals, unhandled promise rejections, missing `await`, wrong types silenced with `as any`).
- Error handling: swallowed errors, generic messages that hide the cause, no handling of non-200 responses.
- Type safety: `any`, non-null assertions hiding real nulls, untyped JSON parsing.
- Dead code, commented-out blocks, leftover debug logs, duplicated blocks.
- Tests: new non-trivial logic without tests when the repo has a test setup (minor unless the logic is risky).
- PR description vs. diff: undisclosed changes (e.g. the title says "add provider" but the diff also refactors settings) — flag as minor and mention in the summary.

## Breaking changes
- Persisted state: localStorage/IndexedDB keys renamed or reshaped; is old data migrated or will existing users lose settings? Read the before/after load/save code.
- Config: renamed/removed keys in config files, env vars, proxy paths/routes.
- Public surface: removed/renamed exports, routes, CLI flags, API endpoints, URL paths.
- Behavior: existing providers/features behaving differently by default (different default model, endpoint, request format).
- Dependency major-version bumps.
A breaking change with a correct automatic migration is a **minor** (note it). Without migration it is **major**; if it loses user data or breaks the core flow, **blocker**.

## Scoring
Start at **100** and subtract (verified findings only; _(unverified)_ findings deduct nothing):

| Item | Deduction |
|---|---|
| Each blocker | −35 |
| Each major | −12 |
| Each minor | −3 (total minor deduction capped at −15) |
| Typecheck, build, or tests fail *because of this PR* | −15 (once) |
| CI failing | −10 |
| Each mechanical check that could not be run (install, typecheck, lint, tests, build — only those the repo has) | −5 |

Floor at 0. Bands:
- **85–100 → ✅ Safe to merge**
- **60–84 → ⚠️ Merge after fixes**
- **0–59 → ❌ Do not merge**

Any verified blocker forces **❌ Do not merge** regardless of the number. In the report, show each deduction as a line and list the 1–3 fixes that would raise the score the most.
