# Plan 005: Harden the reusable registry-refresh workflow (supply-chain posture)

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- .github/workflows/registry-refresh.yml`
> If the file changed since this plan was written, compare the "Current
> state" excerpts against the live code before proceeding; on a mismatch,
> treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW (workflow text changes; behavior identical for well-formed inputs)
- **Depends on**: none
- **Category**: security
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

`registry-refresh.yml` is a REUSABLE workflow that external consumer repos
(Chalk, Ocular, con4m, COMPASS, the marketing site) invoke on a schedule with
`contents: write` + `pull-requests: write`. Three weaknesses multiply across
that fleet: it executes an UNPINNED `npx shadcn@latest` (an npm-supply-chain
compromise of the shadcn package would run arbitrary code in every consumer's
CI, where a write-capable token is available); its `items` input is
interpolated into a shell loop with no validation; and its actions are pinned
by mutable tag rather than commit SHA. Note: this is hardening, not a live
exploit — the audit confirmed the env-var indirection and quoting prevent
direct command injection today.

## Current state

`.github/workflows/registry-refresh.yml` (89 lines). The relevant excerpts:

Inputs (lines 22-31): `items` (string, default `"theme"`, described as
space-separated) and `working-directory` (string, default `"."`). No
validation on either.

Refresh step (lines 51-64):

```yaml
      - name: Refresh registry items
        id: refresh
        working-directory: ${{ inputs.working-directory }}
        env:
          ITEMS: ${{ inputs.items }}
        run: |
          if [ ! -f components.json ]; then
            echo "No components.json here; nothing to refresh."
            echo "changed=false" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          for item in $ITEMS; do
            npx --yes shadcn@latest add "@crashoverride/${item}" --overwrite --yes
          done
```

Action pins (lines 43, 47): `actions/checkout@v4`, `actions/setup-node@v5` —
tags, not SHAs.

In-repo exemplar for input validation: `.github/workflows/visual-regression.yml`
already validates a ref input with a conservative `case` pattern before use
(its comment: "inputs.ref comes in via an env var (never interpolated into
the shell) and is validated against a conservative branch-name pattern before
use"):

```yaml
        env:
          TARGET_REF: ${{ inputs.ref }}
        run: |
          case "$TARGET_REF" in
            *[!A-Za-z0-9._/-]*|""|-*)
              echo "Refusing unsafe ref: $TARGET_REF"; exit 1 ;;
          esac
```

Repo devDependency: `"shadcn": "^4.10.0"` (package.json) — the major this
registry is built and tested against.

## Commands you will need

| Purpose          | Command                                              | Expected on success |
|------------------|------------------------------------------------------|---------------------|
| YAML well-formed | `node -e "const fs=require('fs');const yaml=require('yaml');yaml.parse(fs.readFileSync('.github/workflows/registry-refresh.yml','utf8'));console.log('ok')"` | prints `ok` (the `yaml` package ships with npm's tree; if not resolvable, see STOP conditions) |
| Workflow lint    | `actionlint .github/workflows/registry-refresh.yml` (only if `actionlint` is installed; skip otherwise) | no errors |

## Scope

**In scope**:
- `.github/workflows/registry-refresh.yml`

**Out of scope**:
- `ci.yml`, `pages.yml`, `visual-regression.yml` — plans 001/009 own those.
- README's "Staying current" snippet — the caller interface (`items`,
  `working-directory`, `token`) does not change, so docs stay valid.
- Tokens/permissions redesign (e.g. switching to a GitHub App) — bigger
  decision, out of scope.

## Git workflow

- Branch: `advisor/005-harden-registry-refresh`
- Conventional commit, e.g. `ci(security): validate inputs and pin supply chain in registry-refresh`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Validate `items` before use

At the top of the "Refresh registry items" `run:` block (before the
`components.json` check), add — modeled on the visual-regression exemplar:

```bash
case "$ITEMS" in
  *[!a-zA-Z0-9_\ -]*|"")
    echo "Refusing unsafe items list: $ITEMS"; exit 1 ;;
esac
```

This allows only letters, digits, `_`, `-`, and spaces (registry item names
are kebab-case; see `registry.json`).

**Verify**: `bash -c 'ITEMS="theme button"; case "$ITEMS" in *[!a-zA-Z0-9_\ -]*|"") echo BAD;; *) echo OK;; esac'`
→ `OK`, and the same with `ITEMS='theme;rm -rf /'` → `BAD`.

### Step 2: Pin the shadcn CLI version

Replace `shadcn@latest` with the exact major the registry is tested against:

```bash
npx --yes shadcn@4 add "@crashoverride/${item}" --overwrite --yes
```

(Major pin `@4`: consumers keep getting v4 fixes without this repo shipping a
workflow release per shadcn patch; an exact pin would be stronger but goes
stale. Add a comment line above it: `# Pinned to the shadcn major this
registry is built/tested with. Bump deliberately.`)

**Verify**: `grep -n "shadcn@4 add" .github/workflows/registry-refresh.yml` → 1 match;
`grep -n "shadcn@latest" .github/workflows/registry-refresh.yml` → no matches.

### Step 3: SHA-pin the actions

Replace tag pins with full commit SHAs, keeping the tag as a trailing comment.
Resolve each SHA yourself at execution time (do NOT trust SHAs written in
this plan — verify against the upstream repo):

```
gh api repos/actions/checkout/git/ref/tags/v4 --jq .object.sha
gh api repos/actions/setup-node/git/ref/tags/v5 --jq .object.sha
```

(If the returned object is an annotated tag, dereference it:
`gh api repos/actions/checkout/git/tags/<sha> --jq .object.sha`.)

Result shape:

```yaml
      - uses: actions/checkout@<40-char-sha> # v4
      - uses: actions/setup-node@<40-char-sha> # v5
```

**Verify**: `grep -nE "uses: actions/(checkout|setup-node)@[0-9a-f]{40}" .github/workflows/registry-refresh.yml`
→ 2 matches.

## Test plan

Reusable workflows cannot run from a branch of this repo via vitest; the
gates are textual (done criteria) plus optional `actionlint`. After merge, the
first scheduled consumer run is the live verification — note this in the PR
description.

## Done criteria

- [ ] `case "$ITEMS"` validation present before the refresh loop
- [ ] No occurrence of `shadcn@latest` in the file
- [ ] Both actions SHA-pinned (regex check above)
- [ ] The workflow's input/secret interface unchanged
      (`git diff ec4448c -- .github/workflows/registry-refresh.yml` shows no
      changes under `inputs:` or `secrets:` keys)
- [ ] `git status --porcelain` shows only the one in-scope file
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- The file no longer matches the excerpts (drift since `ec4448c`).
- `gh api` cannot resolve the action SHAs (no network/auth) — do steps 1-2,
  leave step 3 with a TODO comment, and report.
- You find any OTHER `${{ inputs.* }}` interpolated directly inside a `run:`
  block (not via `env:`) — that is a higher-severity finding; report it
  before continuing.

## Maintenance notes

- Dependabot/Renovate can keep SHA pins fresh if configured for
  `github-actions`; consider that as a follow-up (deferred — separate
  decision).
- When this repo moves to shadcn v5, the `shadcn@4` pin must be bumped in the
  same PR as the devDependency bump, or consumer refreshes will vendor files
  generated by a different CLI major than CI tests against.
