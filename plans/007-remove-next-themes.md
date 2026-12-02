# Plan 007: Remove the unused next-themes dependency

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- package.json package-lock.json`
> If package.json changed since this plan was written, re-run the grep in
> "Current state" before proceeding; on a mismatch, treat it as a STOP
> condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: tech-debt
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

`next-themes` is declared in `dependencies` but imported nowhere. It costs
install weight and, worse, signals a contract that does not exist: the
toaster and theme system deliberately read the document root directly so that
NO theme provider is required. Removing the dep makes the manifest tell the
truth.

## Current state

- `package.json:55` — `"next-themes": "^0.4.6"` under `dependencies`.
- Zero imports: `grep -rn "next-themes" src/ --include='*.ts*'` matches only
  two PROSE mentions (verified at `ec4448c`):
  - `src/registry/crashoverride/ui/toaster.tsx:12` — comment saying "...so no
    next-themes provider is required" (correct; keep).
  - `src/docs/Theming.mdx:26` — "Add `class="dark"` ... (the `next-themes`
    convention)." (descriptive prose; keep).
- `registry.json:770` — the toast item's npm deps are `["sonner"]` only, so
  consumers never receive next-themes from the registry either; this is
  purely this repo's own manifest hygiene.

## Commands you will need

| Purpose   | Command                        | Expected on success |
|-----------|--------------------------------|---------------------|
| Remove    | `npm uninstall next-themes`    | exit 0; package.json + lockfile updated |
| Typecheck | `npx tsc -b`                   | exit 0              |
| Tests     | `npm run test`                 | all pass (run `npm run registry:build` first if `public/r/` is absent) |
| Storybook | `npm run build-storybook`      | exit 0              |

## Scope

**In scope**:
- `package.json`, `package-lock.json` (via `npm uninstall` only — no manual lockfile edits)

**Out of scope**:
- `src/registry/crashoverride/ui/toaster.tsx` and `src/docs/Theming.mdx` —
  their prose mentions are accurate documentation of conventions, not code
  references. Do not edit them.
- Every other dependency — this plan removes exactly one package.

## Git workflow

- Branch: `advisor/007-remove-next-themes`
- Conventional commit, e.g. `chore(deps): remove unused next-themes`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Confirm it is still unused

`grep -rn "from \"next-themes\"\|from 'next-themes'" src/ .storybook/ 2>/dev/null`
→ MUST return no matches. (Also check `.storybook/` — Storybook config can
import theme tooling; at `ec4448c` it does not.)

### Step 2: Remove it

`npm uninstall next-themes`

**Verify**: `npm ls next-themes` → prints `(empty)` or errors with "not
found"; `grep -c next-themes package.json` → `0`.

### Step 3: Full gate

**Verify**: `npx tsc -b && npm run lint && npm run registry:build && npm run test && npm run build-storybook`
→ all exit 0.

## Test plan

No new tests. The gate is that nothing breaks without the package, proven by
step 3 (typecheck catches a missed import; Storybook build catches addon-level
usage).

## Done criteria

- [ ] `grep -c next-themes package.json` → `0`
- [ ] `npm run test` and `npm run build-storybook` exit 0
- [ ] `git status --porcelain` shows only `package.json` and `package-lock.json`
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- Step 1's grep finds a real import (someone started using it since
  `ec4448c`).
- `npm uninstall` rewrites unrelated parts of the lockfile beyond removing
  the package subtree (e.g. an npm version difference reformats the file) —
  report rather than committing a noisy lockfile diff.

## Maintenance notes

- If a future story or doc wants to DEMONSTRATE next-themes integration, it
  belongs in devDependencies at that point, not dependencies.
- Reviewer: the diff should be small; scrutinize the lockfile hunk count.
