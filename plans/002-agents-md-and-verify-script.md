# Plan 002: Agent/contributor contract (CLAUDE.md + AGENTS.md) and a one-command verify

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- package.json CLAUDE.md AGENTS.md`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: plans/001-ci-typecheck-lint-gates.md (uses its `typecheck` script; if 001 has not landed, add that script as described there first)
- **Category**: dx
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

Neither `CLAUDE.md` nor `AGENTS.md` exists, and verification is four separate
commands a contributor must remember in the right order. Every coding agent
(including the executors of the other plans in this directory) re-derives the
token pipeline, the component recipe, and the verification sequence from
scratch each session. A 1-page contract file plus `npm run verify` makes every
future change cheaper and safer.

## Current state

- Repo root has `README.md` and `CONTRIBUTING.md` but no `CLAUDE.md`/`AGENTS.md`
  (`ls CLAUDE.md AGENTS.md` → no matches at `ec4448c`).
- `package.json` scripts (lines 6-17) are à la carte: `dev`, `build`
  (`tsc -b && vite build`), `lint`, `preview`, `test` (`vitest run`),
  `theme:build`, `registry:build` (`npm run theme:build && shadcn build &&
  node scripts/version-registry.mjs`), `storybook`, `build-storybook`,
  `test:storybook`, `test:visual`. CONTRIBUTING.md's "Verify before opening a
  PR" section lists 4 commands to run manually.
- Facts the contract file must capture (all verified in-repo at `ec4448c`):
  - **What this repo is**: a public shadcn registry (`@crashoverride`) for
    Crash Override's marketing properties and OSS projects; the product
    Console/Platform is explicitly NOT in scope yet (README scope note).
  - **Token flow**: `crashappsec/brand-visual` repo → npm dep
    `@crashoverride/brand-tokens` (pinned `#v1.0.1` in package.json) →
    `scripts/build-theme-tokens.mjs` materializes
    `src/registry/crashoverride/theme/tokens.css` (deterministic, never
    hand-edited; CI gate: `git diff --exit-code` on that file) →
    `shadcn build` emits `public/r/*.json` → `scripts/version-registry.mjs`
    copies them to `public/r/v{major}/` (major from `registry-version.json`)
    → GitHub Pages serves them.
  - **Component recipe** (CONTRIBUTING.md): every item = entry in
    `registry.json` + source under `src/registry/crashoverride/{ui,blocks}/`
    + test in `src/test/{ui,blocks}/` + story + specimen entry in
    `src/specimen/App.tsx`.
  - **Conventions**: theme through semantic Tailwind classes only
    (`bg-primary`, `text-muted-foreground`, `font-display`...) — never
    hardcode colors/fonts; `cn` imported from
    `@/registry/crashoverride/lib/utils`; keep Radix `asChild` support;
    components carry `data-slot` attributes; **no em-dashes in code comments**
    (brand rule, see commit `b669a63`); conventional commit messages.
  - **Test layout**: stock components get render smoke tests, brand
    components/blocks get behavior assertions (exemplar:
    `src/test/blocks/service-table.test.tsx`); visual baselines are per-OS,
    `-linux` set is generated in CI, not locally.

## Commands you will need

| Purpose   | Command                  | Expected on success |
|-----------|--------------------------|---------------------|
| Install   | `npm ci`                 | exit 0              |
| Lint      | `npm run lint`           | exit 0              |
| Typecheck | `npm run typecheck`      | exit 0 (from plan 001) |
| Registry  | `npm run registry:build` | exit 0, writes `public/r/` |
| Tests     | `npm run test`           | all pass            |

## Scope

**In scope** (the only files you should create/modify):
- `CLAUDE.md` (create)
- `AGENTS.md` (create)
- `package.json` (add one script)

**Out of scope** (do NOT touch):
- `README.md`, `CONTRIBUTING.md` — the contract file LINKS to them, it does
  not rewrite them.
- `.github/workflows/*` — CI wiring belongs to plans 001/009.

## Git workflow

- Branch: `advisor/002-agents-md-and-verify`
- Conventional commit, e.g. `docs: add agent contract (CLAUDE.md/AGENTS.md) and npm run verify`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Add the `verify` script

In `package.json` scripts, add:

```json
"verify": "npm run lint && npm run typecheck && npm run registry:build && npm run test"
```

Order matters: cheap static checks first; `registry:build` before `test`
because `src/test/registry-build.test.ts` reads `public/r/`.

**Verify**: `npm run verify` → exits 0, all four phases green.

### Step 2: Write `CLAUDE.md`

Create `CLAUDE.md` (~80-120 lines) with exactly these sections, sourcing
content from the facts in "Current state" above (do not invent new policy):

1. `# react-design-system` — two-sentence purpose + the scope note
   (marketing properties + OSS projects; Console NOT in scope).
2. `## Architecture: how a token becomes a consumer component` — the token
   flow chain from "Current state", as a short ordered list. Name the two
   scripts and the staleness gate.
3. `## Commands` — table: dev, verify (the one-command gate), and the
   special-purpose ones (`test:storybook`, `test:visual` with their
   served-storybook prerequisite, copy the 3-line incantation from README's
   "Accessibility" section).
4. `## Adding or changing a component` — the recipe as a 6-item checklist,
   ending with "run `npm run verify`". Link CONTRIBUTING.md for detail.
5. `## Conventions (hard rules)` — the bullet list from "Current state":
   semantic token classes only, `cn` import path, `asChild`, `data-slot`,
   no em-dashes in comments, conventional commits, never edit
   `tokens.css`/`public/r` by hand.
6. `## Things that look editable but are not` — `tokens.css` (generated),
   `public/r/` (generated, gitignored), `frozen/r/` (frozen majors, never
   regenerate), `-linux` visual baselines (CI-generated).

**Verify**: `wc -l CLAUDE.md` → between 60 and 160 lines;
`grep -c "verify" CLAUDE.md` → at least 2.

### Step 3: Write `AGENTS.md`

Create `AGENTS.md` containing the identical content as `CLAUDE.md` (copy the
file). Two real files, not a symlink (symlinks break on some tooling and on
Windows checkouts).

**Verify**: `diff CLAUDE.md AGENTS.md` → no output (identical).

## Test plan

No unit tests for docs. The machine gate is `npm run verify` passing and the
done criteria below.

## Done criteria

Machine-checkable. ALL must hold:

- [ ] `npm run verify` exits 0
- [ ] `CLAUDE.md` and `AGENTS.md` exist and `diff` empty
- [ ] `grep -n "em-dash\|em dash" CLAUDE.md` → at least one match (the brand
      comment rule is captured)
- [ ] `grep -n "tokens.css" CLAUDE.md` → at least one match in the
      "not editable" section
- [ ] `git status --porcelain` shows only the three in-scope files
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- Plan 001's `typecheck` script is absent AND adding it per plan 001 step 1
  fails.
- `npm run verify` fails at any phase on otherwise-unmodified code.
- `CLAUDE.md` or `AGENTS.md` already exists (someone created one since
  `ec4448c`) — reconcile rather than overwrite.

## Maintenance notes

- When CONTRIBUTING.md's recipe changes, CLAUDE.md/AGENTS.md must be updated
  in the same PR — reviewers should treat drift between them as a blocking
  comment.
- If the repo later adopts a docs-sync checker, fold the `diff CLAUDE.md
  AGENTS.md` check into CI.
