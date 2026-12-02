# Plan 004: Validate the full registry build output, not just theme.json

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- src/test/registry-build.test.ts registry.json`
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

Consumers install items from `https://crashappsec.github.io/react-design-system/r/<name>.json`.
The only machine check on that output today is that `theme.json` exists and
mentions `--primary` — one item out of ~69. An item silently dropped from the
build (bad path in `registry.json`, shadcn build regression) becomes a
consumer-facing 404 that nothing here catches.

## Current state

- `src/test/registry-build.test.ts` — the entire file today:

```ts
import { readFileSync, existsSync } from "node:fs"
import { describe, it, expect } from "vitest"

describe("registry build output", () => {
  it("emits a valid theme item", () => {
    const p = "public/r/theme.json"
    expect(existsSync(p)).toBe(true)
    const item = JSON.parse(readFileSync(p, "utf8"))
    expect(item.name).toBe("theme")
    expect(item.type).toBe("registry:style")
    expect(JSON.stringify(item.files)).toMatch(/--primary/)
  })
})
```

- `registry.json` — source of truth at repo root; `items` array where each
  item has `name`, `type` (`registry:style|ui|block|hook`), `files[].path`,
  and most have `registryDependencies` including `"@crashoverride/theme"`
  (per CONTRIBUTING.md: "always include `@crashoverride/theme`").
- `registry-version.json` — `{"major": 1}`; `scripts/version-registry.mjs`
  copies every top-level `public/r/*.json` into `public/r/v1/`.
- `public/r/` is gitignored and produced by `npm run registry:build`
  (= `theme:build && shadcn build && version-registry.mjs`). CI runs
  `registry:build` before `vitest run` (`.github/workflows/ci.yml`), so tests
  may rely on the build output existing.

## Commands you will need

| Purpose       | Command                                          | Expected on success |
|---------------|--------------------------------------------------|---------------------|
| Install       | `npm ci`                                         | exit 0              |
| Build output  | `npm run registry:build`                         | exit 0, `public/r/` populated |
| This test     | `npx vitest run src/test/registry-build.test.ts` | all pass            |
| All tests     | `npm run test`                                   | all pass            |

## Scope

**In scope**:
- `src/test/registry-build.test.ts` (extend)

**Out of scope**:
- `registry.json` itself — if validation reveals a real inconsistency in it,
  that is a STOP condition (report the finding; fixing the manifest is a
  separate decision).
- `scripts/version-registry.mjs` — plan 003 owns the scripts.

## Git workflow

- Branch: `advisor/004-registry-output-validation`
- Conventional commit, e.g. `test(registry): validate full build output against registry.json`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Extend the test file

Keep the existing theme test. Add (deriving everything from `registry.json`
at runtime — hardcode no item names or counts):

```ts
const registry = JSON.parse(readFileSync("registry.json", "utf8"))
const { major } = JSON.parse(readFileSync("registry-version.json", "utf8"))
```

1. `every registry item is emitted`: for each `item` in `registry.items`,
   `public/r/${item.name}.json` exists, parses, and its `name` equals
   `item.name`.
2. `every item's source files exist`: for each item, every `files[].path`
   in `registry.json` exists on disk (catches manifest→source drift).
3. `every non-theme item depends on the theme`: for each item with
   `name !== "theme"`, `item.registryDependencies` includes
   `"@crashoverride/theme"` (read from `registry.json`; this encodes the
   CONTRIBUTING.md rule). If any legitimately exempt item exists, the test
   should fail first — see STOP conditions.
4. `versioned mirror is complete`: `public/r/v${major}/` contains a file for
   every `registry.items[].name`.
5. `sanity floor`: `registry.items.length` is at least 60 (guards against a
   truncated manifest parse, while not hardcoding the exact count).

**Verify**: `npm run registry:build && npx vitest run src/test/registry-build.test.ts`
→ all pass (1 existing + 5 new).

## Test plan

This plan IS tests. Pattern to follow: the existing file itself (node:fs +
vitest, no React). All assertions derive from `registry.json` so the test
never needs editing when items are added.

## Done criteria

- [ ] `npm run registry:build && npm run test` exits 0
- [ ] The file contains 6 `it(` blocks
- [ ] `git status --porcelain` shows only `src/test/registry-build.test.ts`
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- Assertion 3 fails because some existing item genuinely lacks the theme
  dependency: report WHICH items — that is a real audit finding about
  `registry.json`, and silently special-casing it in the test would hide it.
- Assertion 2 fails (a manifest path points at a missing source file) — same
  reasoning.
- `public/r/` is missing after `npm run registry:build` succeeds (pipeline
  drift; the build contract changed).

## Maintenance notes

- When a new item type is added (e.g. `registry:file` targets), assertion 2
  may need to handle `target`-only entries; today the theme item's files have
  both `path` and `target` and `path` exists on disk.
- Reviewer: confirm no hardcoded item names/counts beyond the >=60 floor.
