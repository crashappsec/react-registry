# Plan 008: Scheduled PR automation for @crashoverride/brand-tokens bumps

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- package.json .github/workflows/`
> If the brand-tokens pin or the workflows changed since this plan was
> written, compare the "Current state" excerpts before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: dx
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

The design system pins its token source to a git tag —
`"@crashoverride/brand-tokens": "github:crashappsec/brand-visual#v1.0.1"` —
with no process to learn that upstream published v1.0.2. Brand drift
accumulates invisibly: consumers of THIS registry get automated refresh PRs
(registry-refresh.yml), but the registry itself updates its own canon only
when a human remembers. A weekly check-and-PR workflow closes that gap, and
the repo's existing gates do the safety work: the PR touches `package.json`,
which TRIGGERS the visual-regression workflow, and the tokens.css staleness
gate keeps the materialized output honest.

## Current state

- `package.json:20` — `"@crashoverride/brand-tokens": "github:crashappsec/brand-visual#v1.0.1"`.
- `scripts/build-theme-tokens.mjs` materializes
  `src/registry/crashoverride/theme/tokens.css` from the installed package;
  CI (`.github/workflows/ci.yml:27-28`) fails if the committed file is stale.
- `.github/workflows/visual-regression.yml` triggers on `pull_request` paths
  including `package.json` and `src/registry/crashoverride/theme/**` — so a
  bump PR automatically gets a visual diff against committed baselines.
- In-repo exemplar for "branch + commit + PR via gh" shell:
  `.github/workflows/registry-refresh.yml:77-88` (git checkout -B, add,
  commit, push -f, `gh pr create ... || echo "PR already open..."`).
- Upstream tags are listable without auth (public repo):
  `git ls-remote --tags https://github.com/crashappsec/brand-visual 'v*'`.

## Commands you will need

| Purpose            | Command                                                            | Expected on success |
|--------------------|--------------------------------------------------------------------|---------------------|
| List upstream tags | `git ls-remote --tags https://github.com/crashappsec/brand-visual 'v*'` | tag list incl. `refs/tags/v1.0.1` |
| Local pipeline     | `npm run theme:build`                                              | exit 0              |
| Staleness check    | `git diff --exit-code src/registry/crashoverride/theme/tokens.css` | exit 0 when current |

## Scope

**In scope**:
- `.github/workflows/brand-tokens-bump.yml` (create)

**Out of scope**:
- `package.json` — the WORKFLOW edits the pin at runtime; this plan commits
  no pin change itself.
- `registry-refresh.yml` (plan 005), `ci.yml` (plan 001), `visual-regression.yml`.
- Auto-merge logic — refresh PRs are reviewed by a human; the visual diff is
  exactly the thing a person should look at.

## Git workflow

- Branch: `advisor/008-brand-tokens-bump-automation`
- Conventional commit, e.g. `ci: weekly brand-tokens bump check opens a refresh PR`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Create the workflow

`.github/workflows/brand-tokens-bump.yml`, shaped as follows (follow the
shell style of registry-refresh.yml; validate everything before use):

```yaml
name: Brand tokens bump
on:
  schedule:
    - cron: "17 6 * * 1" # Mondays 06:17 UTC
  workflow_dispatch: {}
permissions:
  contents: write
  pull-requests: write
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: "22"
          cache: "npm"
      - name: Find newest upstream vX.Y.Z tag
        id: latest
        run: |
          CURRENT=$(node -p "require('./package.json').dependencies['@crashoverride/brand-tokens'].split('#')[1]")
          LATEST=$(git ls-remote --tags https://github.com/crashappsec/brand-visual 'v*' \
            | awk -F/ '{print $NF}' | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1)
          echo "current=$CURRENT" >> "$GITHUB_OUTPUT"
          echo "latest=$LATEST"   >> "$GITHUB_OUTPUT"
          if [ -n "$LATEST" ] && [ "$LATEST" != "$CURRENT" ]; then
            echo "bump=true" >> "$GITHUB_OUTPUT"
          else
            echo "bump=false" >> "$GITHUB_OUTPUT"
          fi
      - name: Bump, rematerialize, open PR
        if: steps.latest.outputs.bump == 'true'
        env:
          GH_TOKEN: ${{ github.token }}
          LATEST: ${{ steps.latest.outputs.latest }}
        run: |
          case "$LATEST" in
            v[0-9]*.[0-9]*.[0-9]*) ;;
            *) echo "Refusing unsafe tag: $LATEST"; exit 1 ;;
          esac
          npm pkg set "dependencies.@crashoverride/brand-tokens=github:crashappsec/brand-visual#${LATEST}"
          npm install
          npm run theme:build
          BRANCH="chore/brand-tokens-${LATEST}"
          git config user.name "co-design-refresh"
          git config user.email "design-system@crashoverride.com"
          git checkout -B "$BRANCH"
          git add package.json package-lock.json src/registry/crashoverride/theme/tokens.css
          git commit -m "chore(theme): bump brand-tokens to ${LATEST}"
          git push -f origin "$BRANCH"
          gh pr create \
            --title "chore(theme): bump brand-tokens to ${LATEST}" \
            --body "Automated bump from $(date -u +%F 2>/dev/null || echo upstream). Visual-regression CI will diff the rendered output; review it before merging." \
            || echo "PR already open for $BRANCH; updated in place."
```

Note the same org caveat as registry-refresh.yml: PRs from `github.token` do
not trigger CI; if the org requires CI on these PRs, the operator must later
wire a PAT/App token (out of scope here — leave the default and note it in a
workflow comment).

### Step 2: Validate the shell logic locally

Run the tag-detection snippet standalone:

```bash
CURRENT=$(node -p "require('./package.json').dependencies['@crashoverride/brand-tokens'].split('#')[1]")
LATEST=$(git ls-remote --tags https://github.com/crashappsec/brand-visual 'v*' \
  | awk -F/ '{print $NF}' | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1)
echo "current=$CURRENT latest=$LATEST"
```

**Verify**: prints `current=v1.0.1 latest=v<something>` with both fields
non-empty.

## Test plan

No vitest coverage for workflows. The local snippet run (step 2) is the logic
test; the first `workflow_dispatch` run after merge is the integration test —
note that in the PR description.

## Done criteria

- [ ] `.github/workflows/brand-tokens-bump.yml` exists, includes a
      `schedule:` trigger, a `workflow_dispatch:` trigger, tag-format
      validation (`case "$LATEST"`), and stages exactly the three files
      (package.json, package-lock.json, tokens.css)
- [ ] Step 2's snippet prints both values
- [ ] `git status --porcelain` shows only the new workflow file
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- `git ls-remote` cannot reach the upstream repo (network/auth) — the
  detection design needs rethinking, not improvising.
- The brand-tokens pin format in package.json is no longer
  `github:owner/repo#vX.Y.Z` (the `split('#')` parse would silently break).
- You consider adding auto-merge — explicitly out of scope.

## Maintenance notes

- If brand-visual ever publishes to npm proper, replace this workflow with
  Renovate/Dependabot (they do not track git-tag deps well, which is why this
  hand-rolled checker exists).
- A MAJOR brand-tokens bump (v2.x) will open a PR like any other; the human
  reviewing it must check the registry major policy (registry-version.json
  runbook in scripts/version-registry.mjs) before merging.
