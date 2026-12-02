# Plan 009: Cache Playwright browsers in CI (and the honest verdict on Storybook build dedup)

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- .github/workflows/ci.yml .github/workflows/visual-regression.yml`
> If either file changed since this plan was written, compare the "Current
> state" excerpts against the live code before proceeding; on a mismatch,
> treat it as a STOP condition. (Plan 001 also edits ci.yml — land 001 first
> and expect its two added lines in the diff.)

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: plans/001-ci-typecheck-lint-gates.md (both edit ci.yml; execute in order to avoid conflicts)
- **Category**: perf
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

Three CI jobs run `npx playwright install --with-deps chromium` from scratch
on every run: a ~150-300 MB browser download per job per run. An
`actions/cache` keyed on the Playwright version makes warm runs skip the
download entirely (system deps still install; they are apt packages and
cannot be cached this way).

The audit also flagged Storybook being built by multiple jobs (ci.yml `a11y`,
visual-regression `verify`, pages.yml `deploy`). Investigation verdict:
NOT worth deduplicating — the three builds live in different workflows with
different triggers (push/PR vs token-path PR vs main push), so sharing
requires cross-workflow artifact plumbing keyed on SHA with a race when two
workflows start simultaneously. The complexity exceeds the ~2-4 min saved.
This plan records that verdict; do not attempt it here.

## Current state

The three install sites (verified at `ec4448c`):

- `.github/workflows/ci.yml` `a11y` job: `- run: npx playwright install --with-deps chromium`
  (directly after `npm ci`).
- `.github/workflows/visual-regression.yml` `verify` job (~line 34): same line.
- `.github/workflows/visual-regression.yml` `update-baselines` job (~line 81): same line.

No `actions/cache` exists in any workflow
(`grep -rn "actions/cache" .github/workflows/` → no matches); the only
caching is `actions/setup-node` `cache: "npm"`.

Playwright's browser store on Linux runners is `~/.cache/ms-playwright`. The
repo's Playwright version comes from the lockfile
(`@playwright/test` `^1.60.0` in package.json devDependencies).

## Commands you will need

| Purpose                  | Command                                                              | Expected on success |
|--------------------------|----------------------------------------------------------------------|---------------------|
| Resolve playwright version | `node -p "require('@playwright/test/package.json').version"`       | e.g. `1.60.x`       |
| Workflow lint (optional) | `actionlint .github/workflows/ci.yml .github/workflows/visual-regression.yml` | no errors |

## Scope

**In scope**:
- `.github/workflows/ci.yml` (a11y job only)
- `.github/workflows/visual-regression.yml` (both jobs)

**Out of scope**:
- `pages.yml` — it runs no Playwright.
- Storybook build dedup — investigated and rejected (see "Why this matters");
  recording the verdict is part of this plan's value.
- The ci.yml `build` job — owned by plan 001.

## Git workflow

- Branch: `advisor/009-playwright-cache`
- Conventional commit, e.g. `ci(perf): cache Playwright browsers across runs`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Add the cache block to each of the three jobs

Insert immediately BEFORE each `npx playwright install --with-deps chromium`
step, in all three locations:

```yaml
      - name: Resolve Playwright version
        id: pw
        run: echo "version=$(node -p "require('@playwright/test/package.json').version")" >> "$GITHUB_OUTPUT"
      - name: Cache Playwright browsers
        uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ runner.os }}-${{ steps.pw.outputs.version }}
```

(The resolve step must come after `npm ci`, which is already above the
install line in all three jobs. Keep the existing
`npx playwright install --with-deps chromium` line unchanged: on a cache hit
the download is skipped automatically and only system deps install; on a miss
it populates the cache path.)

**Verify**: `grep -c "actions/cache@v4" .github/workflows/ci.yml` → `1`;
`grep -c "actions/cache@v4" .github/workflows/visual-regression.yml` → `2`;
`grep -c "ms-playwright" .github/workflows/*.yml` → `3` total.

### Step 2: Sanity-check YAML

If `actionlint` is installed run it on both files; otherwise confirm
indentation matches the surrounding steps exactly (cache blocks sit at the
same `-` depth as `- run:` lines).

## Test plan

No local test can exercise Actions caching. Post-merge observation criteria
for whoever reviews the first runs: the second run of any affected job shows
"Cache restored from key: playwright-Linux-..." and the install step takes
seconds instead of minutes. Note this in the PR description.

## Done criteria

- [ ] The three grep counts in Step 1's verify hold
- [ ] Each cache block appears BEFORE its `playwright install` line and AFTER `npm ci`
- [ ] No other lines in either workflow changed
      (`git diff` shows only additions)
- [ ] `plans/README.md` status row updated (and the Storybook-dedup verdict
      noted in its "considered and rejected" section if not already there)

## STOP conditions

Stop and report back (do not improvise) if:

- The install lines are no longer `npx playwright install --with-deps chromium`
  (someone changed browser strategy since `ec4448c`).
- You are tempted to also restructure jobs or share Storybook builds — out of
  scope by explicit verdict.

## Maintenance notes

- The cache key includes the Playwright version, so version bumps naturally
  miss once then re-warm. No manual invalidation needed.
- If a future plan adds a fourth Playwright job, copy the same two steps.
