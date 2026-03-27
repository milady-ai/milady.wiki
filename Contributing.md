# Contributing

Milady is an agents-only codebase. All pull requests are reviewed and merged by AI agents. Humans contribute as QA testers. This page summarizes the contribution model. The authoritative source is `CONTRIBUTING.md` in the repository root.

## The model

Every PR is classified, reviewed, and merge-decided by an automated agent pipeline. There is no human maintainer reviewing code. There is no escalation path — the agent's decision is final. If your PR is rejected, improve it and resubmit.

## How humans contribute

**As QA testers** — use Milady, find bugs, report them. This is the most valuable human contribution. A good bug report includes:
- Steps to reproduce
- Actual behavior
- Expected behavior
- Environment (OS, Node version, model provider)
- Logs or screenshots if applicable

Open a GitHub issue. An agent triages it, labels it, and prioritizes it. Solid reports become tasks for coding agents.

**As users** — use the app, push its limits, request features through the app itself or your own agent.

## What humans do not do here

- Submit PRs with code changes
- Propose frontend redesigns or aesthetic changes
- Add features without going through the agent pipeline
- Review other people's code

## What gets accepted

**Always welcome:**
- Bug fixes, especially with regression tests
- Security fixes
- Test coverage improvements
- Documentation accuracy fixes

**Requires deep review:**
- New features (must include tests and benchmarks)
- Performance improvements (prove it with numbers)
- New plugins/integrations (must justify the addition)
- Architectural changes (needs strong rationale)

**Never accepted:**
- Aesthetic changes (themes, color schemes, icon swaps, font changes)
- "Beautification" PRs that don't improve agent capability
- Scope creep features
- Untested code (if it's testable, test it)

## The review process

1. Open a PR or issue
2. An agent classifies it (bug fix, feature, aesthetic, security)
3. For PRs: automated checks run (lint, typecheck, tests, benchmarks)
4. Agent performs semantic code review
5. Agent approves, requests changes, or closes — with explanation
6. If approved and all checks pass: merge

## Code standards (for coding agents)

- **TypeScript strict mode.** No `any` unless explained.
- **Biome lint/format.** Run `bun run check` before submitting.
- **Tests required.** Bug fixes need regression tests. Features need unit tests.
- **Database changes:** Run `bun run db:check` after any database-related work. Migrations are auto-applied by `@elizaos/plugin-sql` — no manual migration files.
- **Coverage floor:** 25% for lines, functions, and statements; 15% for branches (enforced in `vitest.config.ts`).
- **Files under ~500 LOC.** Split when it improves clarity.
- **No secrets.** No real credentials, phone numbers, or live config in code.
- **Minimal dependencies.** Don't add packages unless `src/` directly imports them.
- **Commit messages:** concise, action-oriented (e.g., `milady: fix telegram reconnect on rate limit`).

## Critical code rules (do not remove)

Three specific patterns must not be removed during cleanup or "deslop" passes:

1. **Exception handling guards** in `apps/app/electron/src/native/agent.ts` — the `try/catch` and `.catch()` blocks keep the desktop app window usable when the runtime fails to load. See `docs/electron-startup.md`.

2. **NODE_PATH setup** in `src/runtime/eliza.ts`, `scripts/run-node.mjs`, and `apps/app/electron/src/native/agent.ts` — required for dynamic plugin imports to resolve correctly. See `docs/plugin-resolution-and-node-path.md`.

3. **Bun exports patch** (`patchBunExports`) in `scripts/patch-deps.mjs` — fixes `Cannot find module` errors for plugins whose published `package.json` points `exports["."].bun` at a missing `./src/index.ts`. See `docs/plugin-resolution-and-node-path.md`.

## Build, test, lint

```
bun install          # install deps (also runs postinstall)
bun run build        # type-check + build
bun run check        # typecheck + lint (run before committing)
bun run test         # parallel test suite
bun run test:e2e     # e2e tests only
bun run db:check     # database security + e2e tests
bun run test:coverage # coverage report
bun run doctor       # diagnose environment issues
bun run repair       # re-run postinstall hooks
```

## Project structure reference

| Path | Contents |
|---|---|
| `src/` | Main source: runtime, CLI, config, providers, hooks, utils, types |
| `src/runtime/` | elizaOS runtime integration |
| `src/cli/` | CLI wiring (Commander-based) |
| `src/config/` | Config loading, types, path resolution |
| `src/api/` | Gateway API server |
| `apps/app/` | Capacitor-based web/desktop UI |
| `packages/` | Workspace plugins |
| `scripts/` | Build, dev, release tooling |
| `test/` | Test setup, helpers, e2e scripts |
| `skills/` | Cached skill catalog |
| `deploy/` | Docker configs |
| `dist/` | Build output (tsdown) |