# Plan 013 (spike): Token-bump visual impact report

> **Executor instructions**: This is a SPIKE plan — the deliverable is a
> design + working prototype script + report, not merged CI changes. Follow
> the steps, honor STOP conditions, and when done update the status row in
> `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- .github/workflows/visual-regression.yml playwright.visual.config.ts src/test/visual/`

## Status

- **Priority**: P3
- **Effort**: M
- **Risk**: LOW (spike)
- **Depends on**: none (reads the visual infra; changes nothing in it yet)
- **Category**: direction
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

Two systems exist but do not talk: the visual-regression suite knows exactly
WHICH stories a token bump restyles, and the registry-refresh workflow opens
PRs in consumer repos saying only "upstream published changes". A consumer
merging a refresh PR today cannot see blast radius. The bridge — a
machine-readable "this token bump visually changed N stories: list" attached
where decisions happen — turns silent restyles into reviewable ones. This
spike designs that bridge and prototypes its hardest part (extracting a
changed-story list from a Playwright run).

## Current state

- `playwright.visual.config.ts` + `src/test/visual/visual-regression.visual.ts`
  — Playwright suite snapshotting Foundations pages + one story per
  component/block family against committed per-OS baselines under
  `src/test/__screenshots__/` (`-darwin` local, `-linux` CI-generated).
- `.github/workflows/visual-regression.yml` `verify` job — on PRs touching
  `package.json` / lockfile / `theme/**`: builds Storybook, serves it, runs
  `npm run test:visual`, and on failure uploads `test-results/` (the
  expected/actual/diff images) as artifact `visual-diff`.
- `.github/workflows/registry-refresh.yml` — the consumer-side PR opener; its
  PR body is static text naming the refreshed items.
- Playwright supports a JSON reporter (`--reporter=json` or the `reporters`
  config option) whose output names each failed test and its attachments —
  the raw material for the changed-story list. (Verify against the installed
  version's docs during the spike; do not assume the schema.)

## Commands you will need

| Purpose             | Command | Expected |
|---------------------|---------|----------|
| Build + serve Storybook | `npm run build-storybook && npx http-server storybook-static -p 6006 -s & npx wait-on http://127.0.0.1:6006` | serving |
| Visual run, JSON out | `npm run test:visual -- --reporter=json` (exact flag per installed Playwright; capture stdout or PLAYWRIGHT_JSON_OUTPUT_NAME) | JSON with per-test status |
| Induce a diff (locally, then revert) | edit one value in `src/registry/crashoverride/theme/globals.css`, re-build storybook, re-run | the JSON now lists failing snapshot tests |

## Scope

**In scope** (spike outputs):
- `plans/013-spike-report.md` (create)
- `scripts/visual-impact-report.mjs` (create — PROTOTYPE, clearly commented
  as such; reads a Playwright JSON report, emits a markdown summary:
  changed-story count + list + artifact pointer)

**Out of scope**:
- Editing `visual-regression.yml` or `registry-refresh.yml` (the follow-up
  implementation plan does that with this spike's design).
- Cross-repo plumbing (getting the report INTO consumer PR bodies) — the
  spike's job is to DESIGN it, not build it.
- Committing any induced visual diff or modified baseline (revert fully).

## Git workflow

- Branch: `advisor/013-spike-token-impact`
- Commit the report + prototype script. Do NOT push or open a PR unless the
  operator instructed it.

## Steps

### Step 1: Produce a real changed-story JSON locally

Run the visual suite once green, then induce a one-token diff (see commands
table), run with the JSON reporter, and save both reports. Revert the token
edit. Record in the report: the JSON schema actually emitted (test titles,
snapshot attachment paths), and whether story IDs are recoverable from test
titles alone.

### Step 2: Prototype `scripts/visual-impact-report.mjs`

Input: path to the Playwright JSON report. Output (stdout): markdown like

```markdown
### Visual impact: 3 of 41 snapshots changed
| Story | Snapshot |
|-------|----------|
| foundations-colors | colors-darwin.png |
...
Full diff images: <artifact link placeholder>
```

Zero new dependencies (node:fs + JSON only, matching the repo's other .mjs
scripts; ESM; no em-dashes in comments).

**Verify**: running it against step 1's failing report prints the table with
the induced story; against the green report prints
`### Visual impact: 0 of N snapshots changed`.

### Step 3: Design the delivery path (report section, no code)

Answer in writing, citing the workflow files:

1. **Producer**: where the summary gets generated (the `verify` job's
   failure path, posted as a PR comment via `gh pr comment` and/or appended
   to the artifact) and what permissions that needs.
2. **Consumer bridge**: how a consumer refresh PR can reference it — options
   to evaluate: (a) registry-refresh PR body links to this repo's latest
   visual-regression run for the corresponding change; (b) this repo
   publishes the impact summary as a release asset / committed file the
   refresh workflow fetches; (c) do nothing cross-repo, keep the report
   producer-side only. Recommend one with reasoning; note the auth/coupling
   cost of each.
3. **Trigger asymmetry**: the visual suite runs on this repo's PRs, but
   consumers refresh from MERGED state — design which run's report is
   authoritative for a given registry state (likely: the merge commit's).

### Step 4: Write `plans/013-spike-report.md`

Sections: JSON schema findings (step 1), prototype usage + sample output
(step 2), delivery design + recommendation (step 3), effort estimate for the
follow-up implementation plan, open questions.

## Test plan

The prototype's test IS step 2's two-run verify (failing report → table;
green report → zero line). No vitest coverage for a spike prototype; the
follow-up plan adds it if the design is approved.

## Done criteria

- [ ] `plans/013-spike-report.md` exists with the four sections
- [ ] `scripts/visual-impact-report.mjs` runs against both saved reports with
      the outputs described in step 2
- [ ] No baseline, theme, or workflow file is modified
      (`git status --porcelain` shows only the two new files)
- [ ] `plans/README.md` status row updated

## STOP conditions

- The installed Playwright version's JSON reporter does not identify snapshot
  failures per test in a parseable way — the design premise fails; report
  what IS available (e.g. the merge-base of `test-results/` directory naming)
  and recommend accordingly.
- Inducing the visual diff will not reproduce locally (e.g. only `-darwin`
  baselines exist and your machine is not macOS) — report the environment
  constraint; do not fabricate the schema from docs alone.

## Maintenance notes

- If plan 009 (Playwright caching) landed, nothing here conflicts; the spike
  only reads workflow files.
- The follow-up implementation should consider surfacing the SAME summary in
  this repo's own token-bump PRs (plan 008's output) — same producer, second
  consumer.
