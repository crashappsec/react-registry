# Plan 001: CI runs typecheck and lint on every push and PR

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- .github/workflows/ci.yml package.json`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: tests
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

This repo is a shadcn registry: it distributes **raw TypeScript source** that
consumer apps compile themselves. A type error or lint violation merged here
ships directly into consumer builds and breaks THEM while this repo's CI stays
green, because CI currently never runs `tsc` or `eslint`. The repo already has
working lint and typecheck commands (both verified exiting 0 at the planned-at
commit), so this is purely additive wiring: add the gates, no violations to fix.

## Current state

- `.github/workflows/ci.yml` — the only push/PR workflow with a build job. It
  is 48 lines and runs exactly: gitleaks secret scan, `npm ci`,
  `npm run registry:build`, a tokens.css staleness check, `npx vitest run`
  (build job), plus a separate `a11y` job. No lint, no typecheck, in this or
  any other workflow (`grep -n "lint\|tsc\|typecheck" .github/workflows/*.yml`
  returns nothing).

Excerpt of the build job as it exists today (`.github/workflows/ci.yml:22-28`):

```yaml
      - uses: actions/setup-node@v5
        with:
          node-version: "22"
          cache: "npm"
      - run: npm ci
      - run: npm run registry:build
      - name: Materialized theme must not be stale
        run: git diff --exit-code src/registry/crashoverride/theme/tokens.css
      - run: npx vitest run
```

- `package.json` scripts (lines 6-17): has `"build": "tsc -b && vite build"`
  and `"lint": "eslint ."`, but no standalone `typecheck` script. `tsc -b`
  works as a pure typecheck because `tsconfig.app.json` sets `"noEmit": true`
  and writes its buildinfo to `node_modules/.tmp/` (verified).
- Baseline status at `ec4448c`: `npm run lint` exits 0; `npx tsc -b` exits 0.

## Commands you will need

| Purpose   | Command            | Expected on success |
|-----------|--------------------|---------------------|
| Install   | `npm ci`           | exit 0              |
| Typecheck | `npx tsc -b`       | exit 0, no output   |
| Lint      | `npm run lint`     | exit 0              |
| Tests     | `npx vitest run`   | all pass            |

## Scope

**In scope** (the only files you should modify):
- `package.json` (add one script)
- `.github/workflows/ci.yml` (add two steps)

**Out of scope** (do NOT touch, even though they look related):
- `.github/workflows/visual-regression.yml`, `pages.yml`,
  `registry-refresh.yml` — other plans own those files.
- `eslint.config.js`, `tsconfig*.json` — both are correct as-is; this plan
  adds gates, not rules.
- Any source file under `src/` — if lint or typecheck fails on current code,
  that is a STOP condition, not something to fix here.

## Git workflow

- Branch: `advisor/001-ci-typecheck-lint-gates` (repo branches use `feat/...`
  style; an `advisor/` prefix keeps plan work identifiable)
- Conventional commits, matching `git log` style, e.g.
  `ci: gate typecheck and lint on every push and PR`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Add a `typecheck` script

In `package.json`, add to `"scripts"` (keep alphabetical-ish placement near
`test`):

```json
"typecheck": "tsc -b"
```

**Verify**: `npm run typecheck` → exits 0, no errors.

### Step 2: Add lint + typecheck steps to the CI build job

In `.github/workflows/ci.yml`, in the `build` job, insert two steps directly
after `- run: npm ci` and before `- run: npm run registry:build` (fast checks
fail first; neither needs the registry build):

```yaml
      - run: npm run lint
      - run: npm run typecheck
```

**Verify**: `npx tsc -b && npm run lint && npx vitest run` → all exit 0.
(Note: `npx vitest run` requires `npm run registry:build` to have been run
once locally so `public/r/` exists; run it first if `registry-build.test.ts`
fails on a missing file.)

## Test plan

No new test files. The verification IS the change: after this lands, a PR
introducing a type error or lint violation fails CI. To prove the gate works,
optionally (locally only, then revert): add `const x: number = "no"` to any
file under `src/`, run `npm run typecheck`, confirm non-zero exit, revert.

## Done criteria

Machine-checkable. ALL must hold:

- [ ] `npm run typecheck` exits 0
- [ ] `npm run lint` exits 0
- [ ] `grep -c "npm run lint\|npm run typecheck" .github/workflows/ci.yml` → `2`
- [ ] `git status --porcelain` shows only `package.json` and
      `.github/workflows/ci.yml` modified
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- `npm run lint` or `npx tsc -b` fails on the unmodified codebase (the
  baseline has drifted from green since `ec4448c`).
- The build job in `ci.yml` no longer matches the excerpt above.
- Adding the script causes `npm run build` to behave differently (it must
  remain `tsc -b && vite build`, untouched).

## Maintenance notes

- Plan 002 adds an `npm run verify` script that chains these commands; if 002
  has already landed, just confirm `verify` includes `lint` and `typecheck`.
- Reviewer: check the two CI steps are in the `build` job (not `a11y`) and run
  BEFORE `registry:build` so failures surface in seconds, not minutes.
