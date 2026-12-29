# AGENTS.md

Obsidian community plugin `thread-studio` — fork of NoteTweet (`chhoumann/notetweet_obsidian`, MIT, consent `#76`). Always push to `origin` (`MatsuriMW/thread-studio`), never `upstream`. See `CLAUDE.md` for main-vault status (still uses local `notetweet`) and live X API posting confirmation.

## Fork & Security Invariants

- **Naming**: Keep source filenames and internal names (`NoteTweet`, `NoteTweetSettings`) so upstream fixes port cleanly. User-facing text, plugin id (`thread-studio`), and SecretStorage ids (`thread-studio-*`) belong to Thread Studio.
- **Credentials**: Store API keys/tokens in Obsidian encrypted SecretStorage (`src/secrets.ts`; legacy migration in `src/legacyCrypt.ts`), never `data.json`.
- **Logging**: Route user-facing messages through `src/log.ts` (Obsidian `Notice`), not `console.log`.
- **Platform**: Image upload is desktop-only.
- **Artifacts**: `main.js` is git-ignored build output; `styles.css` is hand-written and committed.

> Mechanically enforced (not restated here): inline `consistent-type-imports`, `unused-vars` (`^_`), `prefer-const`, and Obsidian rules (`no-static-styles-assignment`, `prefer-window-timers`, `prefer-active-doc`, `detach-leaves`, `no-global-this`, `no-manual-html-headings`, `no-plugin-name-in-command-name`) → `eslint.config.mjs`. Community directory scan (`obsidianmd.configs.recommended`, includes `no-console`) → `eslint.scan.config.mjs` (`lint:obsidian`). `obsidian-e2e.config.mjs` `defaultData` drift → `tests/e2e-config.test.ts`. `verbatimModuleSyntax` → `tsconfig.json`.

## Module Map

- `src/main.ts`: plugin registration and command wiring.
- `src/xApi.ts`, `src/oauth1.ts`: X API client and OAuth 1.0a signing.
- `src/tweet.ts`: `THREAD START`/`THREAD END` parsing and splitting (280 chars, or 25,000 for X Premium).
- `src/article.ts`: Markdown → X Articles DraftJS conversion.
- `src/settings.ts`, `src/settingsTab.ts`: `DEFAULT_SETTINGS` and settings UI.
- `src/secrets.ts`, `src/legacyCrypt.ts`: SecretStorage and legacy vault migration.
- `src/scheduler.ts`, `src/Modals/`, `src/log.ts`: optional self-hosted scheduler, composer/modals, notices.
- `src/fx.ts` + second half of `styles.css`: composer motion, animated icons, UI sounds.
- Tests: co-located `src/**/*.test.ts` (Vitest, `node` env); `obsidian` aliases to `tests/obsidian.ts` (re-export of `obsidian-test-kit` — extend the shared kit instead of forking local stubs). Live E2E: `tests/e2e/`.

## Tooling & Git Workflow

- **Package manager**: `pnpm` only (no npm/yarn/bun); Node 24 and pnpm pinned in `.mise.toml`.
- **GitHub**: Use `gh`; link issue work with `gh issue develop <issue-number>`.
- **Conventional Commits**: `feat:`, `fix:`, `test:`, `docs:`, `chore:`, `release(version):`. PRs are squash-merged and the PR title drives versioning (enforced by CI `PR Title`).

## Commands

```bash
pnpm run dev                # watch-mode esbuild -> main.js
pnpm run build              # typecheck + production esbuild -> main.js
pnpm run typecheck          # tsc --noEmit (src/)
pnpm run typecheck:e2e      # tsc --noEmit -p tsconfig.e2e.json
pnpm run lint               # eslint . --max-warnings=0
pnpm run lint:obsidian      # community scan ruleset (eslint.scan.config.mjs)
pnpm run test               # Vitest unit suite (node env)
pnpm run test:coverage      # V8 coverage
pnpm run test:e2e           # build + typecheck:e2e + live Obsidian E2E
```

Local pre-PR gate: `pnpm run lint && pnpm run build && pnpm run test && pnpm run typecheck:e2e`.

## Isolated Obsidian Runtime (`obsidian-e2e`)

Never race a shared `dev` vault from a worktree. `obsidian-e2e.config.mjs` links `manifest.json`/`main.js`/`styles.css` and seeds `DEFAULT_SETTINGS`-shaped `data.json` into a worktree-local private-`HOME` instance:

```bash
pnpm run build
pnpm run obsidian:e2e -- eval code='app.vault.getName()'
pnpm run obsidian:e2e -- eval code='Boolean(app.plugins.plugins["thread-studio"])'
pnpm run obsidian:e2e -- dev:errors
eval "$(pnpm run --silent start:e2e-obsidian -- --print-env)" && pnpm run test:e2e
pnpm run stop:e2e-obsidian                # also supports --dry-run / --prune
```

`provision:e2e-vault` and `start:e2e-obsidian` accept `--help`; `start`/`run` automatically reap orphaned instances.

## Evidence-First Bug Triage

- For bugs touching real Obsidian runtime behavior (composer modal, commands, SecretStorage, image upload, settings migration): reproduce in Obsidian first → fix → re-verify in Obsidian (record Obsidian version, platform, vault setup, call, errors, before/after state) → add regression unit tests.
- Confirm reported bugs still reproduce before editing (NoteTweet was substantially rewritten in July 2026).

## Release & PR Checklist

- Bump `version` in `manifest.json`, `package.json`, and `versions.json` together, commit, push matching tag (e.g. `1.0.1`). `.github/workflows/release.yml` checks tag vs manifest, runs `lint`, `lint:obsidian`, `test`, `build`, attests provenance, and publishes `main.js`, `manifest.json`, `styles.css`.
- PRs include: concise user-facing summary, linked issues, screenshots/recordings for visible UI changes, exact commands + Obsidian runtime verification status, and release/migration impact (settings, SecretStorage, X API).
