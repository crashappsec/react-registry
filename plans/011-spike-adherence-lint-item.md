# Plan 011 (spike): Distribute the brand-adherence lint as an installable registry item

> **Executor instructions**: This is a SPIKE plan — the deliverable is a
> written report plus a draft, not merged product code. Follow the steps,
> honor STOP conditions, and when done update the status row in
> `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- .adherence.oxlintrc.json CONTRIBUTING.md registry.json`

## Status

- **Priority**: P3
- **Effort**: M (spike: investigate + prototype + report)
- **Risk**: LOW (spike output is a report and a draft item; nothing consumer-facing merges from this plan alone)
- **Depends on**: none
- **Category**: direction
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

The repo ships a brand-adherence lint ruleset (`.adherence.oxlintrc.json`)
that CONTRIBUTING.md calls "the canonical brand checklist" — and then tells
consumers to hand-copy it, while admitting portability problems ("some rules
(e.g. `no-restricted-syntax`) may not be recognised by every oxlint version.
If the config fails to load, use it as a manual review reference"). The
registry already solves distribution: shadcn v4 items can carry arbitrary
project files. `npx shadcn add @crashoverride/adherence-lint` would replace
copy-paste with versioned, refreshable distribution — and the existing
registry-refresh workflow would keep consumer copies current automatically.

## Current state

- `.adherence.oxlintrc.json` (repo root) — oxlint/eslint-style JSON config:
  plugins `react`, `import`; rules `react/forbid-elements`,
  `no-restricted-imports` (patterns forcing imports through entry points),
  `no-restricted-syntax` (off-system colors/spacing) — all at `warn`.
- `CONTRIBUTING.md` "Brand adherence lint" section — documents
  `npx oxlint --config .adherence.oxlintrc.json src/registry` plus the
  portability caveat quoted above.
- `registry.json` — existing item types in use: `registry:style` (theme, with
  `registry:file` entries carrying a `target`), `registry:ui`,
  `registry:block`. The theme item is the exemplar for file-targeting:

```jsonc
{ "path": "src/registry/crashoverride/theme/globals.css",
  "type": "registry:file", "target": "app/globals.css" }
```

- The repo's own CI does NOT run the adherence lint (only `eslint .` via
  plan 001; the adherence ruleset targets CONSUMER code patterns).

## Commands you will need

| Purpose            | Command                                                       | Expected |
|--------------------|---------------------------------------------------------------|----------|
| Does it load (oxlint)? | `npx --yes oxlint --config .adherence.oxlintrc.json src/registry` | exits; note which rules are skipped/unknown |
| Does it load (eslint)? | prototype-dependent (flat-config wrapper, see step 2)      | exit 0   |
| Registry build     | `npm run registry:build`                                      | exit 0   |

## Scope

**In scope** (spike outputs):
- `plans/011-spike-report.md` (create — the findings report)
- A PROTOTYPE branch state demonstrating the draft item (registry.json entry
  + any new config file under `src/registry/crashoverride/`), left
  uncommitted or on the spike branch — clearly marked draft.

**Out of scope**:
- Merging the item into the published registry (that is the follow-up plan
  this spike informs).
- Rewriting the ruleset's actual rules (what it checks stays as-is).
- CONTRIBUTING.md edits (happen when the real item ships).

## Git workflow

- Branch: `advisor/011-spike-adherence-item`
- Commit the report; prototype may stay on the branch. Do NOT push or open a
  PR unless the operator instructed it.

## Steps

### Step 1: Establish current portability facts

Run the oxlint command above with the CURRENT latest oxlint and record: which
rules load, which warn as unknown, and whether exit behavior changes. Repeat
with the eslint flat-config attempt (step 2 prototype) to fill the
compatibility matrix in the report.

### Step 2: Prototype the distribution shape — answer these questions

1. **Item shape**: does a standalone item with
   `"type": "registry:item"` (or a `files` array of `registry:file` entries
   with `target: ".adherence.oxlintrc.json"`) build cleanly with this repo's
   `shadcn build` (v4)? Prototype the registry.json entry, run
   `npm run registry:build`, inspect `public/r/adherence-lint.json`.
2. **Format**: should the distributed artifact stay an oxlint JSON config, or
   ship as an ESLint flat-config module (`adherence.config.mjs`) that both
   `eslint` and `oxlint` lineages can consume? Prototype whichever the
   step 1 matrix favors; record the trade-off.
3. **Refresh path**: confirm (by reading
   `.github/workflows/registry-refresh.yml` semantics) that a consumer
   listing `adherence-lint` in `items` gets config updates via the existing
   refresh PRs. Note any `--overwrite` caveat for a file consumers may have
   locally edited.

### Step 3: Write the report

`plans/011-spike-report.md` with sections: Compatibility matrix (oxlint
version × rule), Recommended artifact format (with reasoning), Draft
registry.json entry (verbatim), Consumer install/refresh walkthrough,
Open questions, Go/no-go recommendation for the follow-up implementation
plan.

**Verify**: report exists, contains all six sections, and the draft entry
passed a real `npm run registry:build` (paste the emitted
`public/r/adherence-lint.json` into the report).

## Test plan

The spike's "test" is the prototype build: `npm run registry:build` must emit
the draft item, and the compatibility matrix must come from actually running
the linters, not from documentation.

## Done criteria

- [ ] `plans/011-spike-report.md` exists with the six sections
- [ ] The compatibility matrix cites actual command runs (commands + output
      summaries included)
- [ ] A draft `public/r/adherence-lint.json` was produced at least once
      (content embedded in the report; `public/r/` itself is gitignored)
- [ ] Working tree clean apart from the report (prototype reverted or
      clearly staged on the spike branch)
- [ ] `plans/README.md` status row updated

## STOP conditions

- `shadcn build` (v4, as pinned in devDependencies) cannot represent a
  root-targeted config file item at all — report immediately; the follow-up
  may need a different distribution channel (npm package), which changes the
  recommendation fundamentally.
- The oxlint run errors so hard the config is effectively dead — the report
  becomes "fix the config first", and the format question dominates.

## Maintenance notes

- If the recommendation is "go", the follow-up implementation plan should
  also add a CI step here that lints THIS repo's `src/registry` with the
  shipped config — the registry should pass its own brand checklist.
