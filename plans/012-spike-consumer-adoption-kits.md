# Plan 012 (spike): Consumer adoption kit for the named OSS/marketing repos

> **Executor instructions**: This is a SPIKE/DOCS plan — the deliverable is
> an adoption kit in this repo, not changes to other repos. Follow the steps,
> honor STOP conditions, and when done update the status row in
> `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- README.md .github/workflows/registry-refresh.yml`

## Status

- **Priority**: P3
- **Effort**: S-M
- **Risk**: LOW
- **Depends on**: plans/005-harden-registry-refresh-workflow.md (the kit
  documents the workflow; document the hardened version, not the old one)
- **Category**: direction
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

The README scopes this design system to Crash Override's marketing properties
and four named OSS projects (Chalk, Ocular, con4m, COMPASS), and the
registry-refresh reusable workflow exists precisely so those repos stay
current automatically. But nothing ships them a turnkey onboarding: the
"Staying current" README section is written for a reader already in this
repo. A per-consumer adoption kit (checklist + ready-to-commit files) turns
built infrastructure into actual fleet coverage — the gap between "the
workflow exists" and "the four repos use it".

## Current state

- `README.md` "Consume the registry" + "Staying current — automated refresh
  PRs" sections: components.json registries block, `npx shadcn add
  @crashoverride/theme` first (keystone), then items; caller workflow snippet
  (`uses: crashappsec/react-design-system/.github/workflows/registry-refresh.yml@main`,
  `items:` space-separated, cron example `"23 7 * * 1-5"`); requirements:
  org/repo setting "Allow GitHub Actions to create and approve pull
  requests"; PRs from the default token do not trigger consumer CI (PAT/App
  token via the `token` secret fixes that).
- `README.md` "Pinning to a registry major version": pinned consumers use
  `r/v1/{name}.json`; support policy is latest two majors.
- `.github/workflows/registry-refresh.yml` — the reusable workflow
  (inputs: `items`, `working-directory`; secret: `token`).
- No `docs/` directory exists at the repo root (Storybook MDX lives under
  `src/docs/`, which is a different audience — component consumers in
  Storybook, not repo onboarding).

## Commands you will need

| Purpose          | Command                  | Expected |
|------------------|--------------------------|----------|
| Sanity: workflow interface unchanged | `grep -n "items:\|working-directory:\|token:" .github/workflows/registry-refresh.yml` | the three interface points exist |

## Scope

**In scope**:
- `docs/adoption/README.md` (create — the kit's index + universal checklist)
- `docs/adoption/design-refresh.yml` (create — the ready-to-commit caller
  workflow template, commented)
- `README.md` — ONE line added in "Staying current" linking to
  `docs/adoption/`

**Out of scope**:
- Opening PRs against Chalk/Ocular/con4m/COMPASS or any other repo — this
  plan never leaves this repository. (Rolling the kit out is the operator's
  follow-up, possibly via plan-013-style automation later.)
- Changing the reusable workflow itself (plan 005 owns it).

## Git workflow

- Branch: `advisor/012-adoption-kit`
- Conventional commit, e.g. `docs: consumer adoption kit for registry refresh`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Write `docs/adoption/design-refresh.yml`

The caller workflow from README's "Staying current" snippet, expanded with
comments a consumer repo can keep: cron line, `items` guidance ("start with
`theme` plus the components you actually vendored — list them explicitly"),
`working-directory` for monorepos, the `token` secret note (CI on refresh
PRs), and the org setting prerequisite. It must reference the workflow with
`@main` exactly as README documents.

**Verify**: the file is valid YAML
(`node -e "require('yaml').parse(require('fs').readFileSync('docs/adoption/design-refresh.yml','utf8'));console.log('ok')"`
→ `ok`; if the `yaml` module is unavailable, any YAML parser check
substitutes) and `diff <(grep "uses:" docs/adoption/design-refresh.yml) <(grep -A0 "uses: crashappsec" README.md)`
shows the same workflow reference.

### Step 2: Write `docs/adoption/README.md`

Sections:

1. **Who this is for** — the named consumers (Chalk, Ocular, con4m, COMPASS,
   marketing properties) and anyone else consuming `@crashoverride`.
2. **One-time setup checklist** (numbered, copy-paste commands):
   components.json registries block → install theme → install needed items →
   commit `design-refresh.yml` from this kit → flip the org/repo Actions
   setting → (optional) add the `token` secret for CI-on-refresh.
3. **Pin or track?** — the `r/{name}` vs `r/v1/{name}` decision, condensed
   from README with the support policy (latest two majors).
4. **What a refresh PR looks like** — branch name
   `design-refresh/registry`, what to review (visual diff), and that
   no-change runs exit quietly.
5. **Troubleshooting** — the two known gotchas from README/workflow comments:
   PRs not triggering CI (token), and "Allow GitHub Actions to create and
   approve pull requests" disabled.

Every fact must trace to README or the workflow file — this kit restates,
it does not invent policy.

**Verify**: `grep -c "Chalk\|Ocular\|con4m\|COMPASS" docs/adoption/README.md`
→ at least 4; every command block is copy-paste complete (no `<placeholder>`
except repo-specific item lists, which are marked).

### Step 3: Link the kit from README

In "Staying current", add one line:
`> Adopting in your repo? Use the turnkey kit in [docs/adoption/](./docs/adoption/).`

**Verify**: `grep -n "docs/adoption" README.md` → 1 match.

## Test plan

Docs plan: the gates are the verifies above plus one dry read-through — a
reader following ONLY `docs/adoption/README.md` never needs to open this
repo's other files to complete setup.

## Done criteria

- [ ] Both kit files exist; YAML parses; README links once
- [ ] No facts in the kit contradict README or the workflow inputs
- [ ] `git status --porcelain` shows only the three in-scope files
- [ ] `plans/README.md` status row updated

## STOP conditions

- Plan 005 changed the workflow's interface (inputs/secrets) in a way
  README has not caught up with — reconcile against the WORKFLOW (source of
  truth), and flag the README drift in your report.
- You are tempted to open PRs in consumer repos — explicitly out of scope.

## Maintenance notes

- When plan 011's adherence-lint item ships, add it to the kit's recommended
  `items` list.
- The kit duplicates a small amount of README content by design (turnkey >
  DRY here); reviewers should expect that and check consistency instead.
