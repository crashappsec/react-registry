# Plan 010: Migrate from 26 individual @radix-ui/react-* packages to the unified radix-ui package

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- package.json registry.json src/registry/crashoverride/`
> Substantial drift in ui/ components since `ec4448c` means the file
> inventory below must be regenerated before proceeding.

## Status

- **Priority**: P3
- **Effort**: L
- **Risk**: MED (touches ~50 source files AND the consumer-facing dependency
  lists in registry.json)
- **Depends on**: plans/003-test-build-scripts.md and
  plans/004-registry-output-validation.md (the safety net this migration
  relies on), plans/001-ci-typecheck-lint-gates.md (CI must typecheck)
- **Category**: migration
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

shadcn upstream distributes components importing from the unified `radix-ui`
package; this repo still uses 26 individual `@radix-ui/react-*` packages.
Staying behind means: a 26-row version surface to keep coherent, drift from
upstream shadcn sources (every future component pulled from upstream must be
hand-rewritten back to scoped imports), and consumer installs that mix both
styles once any new item ships unified imports. Migrating aligns the registry
with the ecosystem default. This is a deliberate, mechanical migration —
the win is consistency and maintenance, not features; if the operator prefers
to defer it, that is a legitimate call (hence P3).

## Current state

- `package.json:21-46` — 26 `@radix-ui/react-*` dependencies (accordion,
  alert-dialog, aspect-ratio, avatar, checkbox, collapsible, context-menu,
  dialog, dropdown-menu, hover-card, label, menubar, navigation-menu,
  popover, progress, radio-group, scroll-area, select, separator, slider,
  slot, switch, tabs, toggle, toggle-group, tooltip).
- Import style in components (one exemplar; the others match):
  `src/registry/crashoverride/ui/accordion.tsx` imports
  `import * as AccordionPrimitive from "@radix-ui/react-accordion"`.
  Unified style replaces this with
  `import { Accordion as AccordionPrimitive } from "radix-ui"`.
- `registry.json` — items list scoped packages in their `dependencies`
  arrays (e.g. the `layout` item: `"dependencies": ["@radix-ui/react-slot"]`).
  These arrays are CONSUMER-FACING: `npx shadcn add` installs them into
  consumer apps.
- Safety net at `ec4448c`: 64 ui smoke tests + 3 block tests + theme/registry
  tests (vitest), axe a11y suite over Storybook, Playwright visual baselines.
  The visual-regression workflow triggers on `package.json` changes — this
  migration will get a full visual diff automatically.

Generate the authoritative inventory at execution time:

```bash
grep -rln "@radix-ui/react-" src/registry/crashoverride/ --include='*.tsx' | sort
grep -n "@radix-ui/react-" registry.json
```

## Commands you will need

| Purpose    | Command                          | Expected on success |
|------------|----------------------------------|---------------------|
| Install    | `npm install radix-ui` then `npm uninstall <the 26 scoped packages>` | exit 0 |
| Typecheck  | `npx tsc -b`                     | exit 0              |
| Tests      | `npm run registry:build && npm run test` | all pass    |
| Storybook  | `npm run build-storybook`        | exit 0              |
| A11y       | (after serving storybook-static) `npm run test:storybook -- --url http://127.0.0.1:6006` | all pass |
| Visual     | `npm run test:visual`            | all pass vs `-darwin` baselines locally |

## Scope

**In scope**:
- `package.json`, `package-lock.json` (dependency swap)
- Every file matched by the inventory grep under `src/registry/crashoverride/`
- `registry.json` (`dependencies` arrays only — no other fields)

**Out of scope**:
- `vaul` (drawer), `sonner`, `cmdk`, `embla-carousel-react`, `input-otp`,
  `react-day-picker`, `recharts` — not Radix; untouched.
- Component behavior, props, styling, `data-slot` attributes — this is an
  import-source change ONLY. Any visual diff is a defect.
- `frozen/r/` if present — frozen majors are never regenerated.

## Git workflow

- Branch: `advisor/010-radix-unified`
- One commit per step is fine; final message e.g.
  `refactor(deps): migrate to unified radix-ui package`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Confirm the unified package covers every primitive in use

`npm install radix-ui` (adds it alongside the scoped packages temporarily).
Then for each of the 26 primitives, confirm the named export exists:

```bash
node -e "const r=require('radix-ui'); for (const n of ['Accordion','AlertDialog','AspectRatio','Avatar','Checkbox','Collapsible','ContextMenu','Dialog','DropdownMenu','HoverCard','Label','Menubar','NavigationMenu','Popover','Progress','RadioGroup','ScrollArea','Select','Separator','Slider','Slot','Switch','Tabs','Toggle','ToggleGroup','Tooltip'].sort()) { if (!r[n]) { console.error('MISSING: '+n); process.exitCode=1 } } console.log('coverage ok')"
```

**Verify**: prints `coverage ok`. If anything is MISSING → STOP condition.

### Step 2: Rewrite source imports

For each file in the inventory, change the namespace import to the unified
named import. Pattern (accordion shown; apply mechanically):

```diff
-import * as AccordionPrimitive from "@radix-ui/react-accordion"
+import { Accordion as AccordionPrimitive } from "radix-ui"
```

Special case `slot`: usages may import `{ Slot }` directly; unified form is
`import { Slot } from "radix-ui"` (and `Slot.Root` vs `Slot` — check each
usage compiles; the layout primitives in `ui/layout.tsx` use Slot with
asChild).

**Verify after the sweep**:
`grep -rn "@radix-ui/react-" src/ --include='*.tsx' --include='*.ts'` → no matches;
`npx tsc -b` → exit 0.

### Step 3: Update registry.json dependency arrays

Replace every `"@radix-ui/react-<x>"` entry in any `dependencies` array with
`"radix-ui"` (dedupe within each array).

**Verify**: `grep -c "@radix-ui" registry.json` → `0`;
`npm run registry:build` → exit 0; then
`grep -rl '"radix-ui"' public/r/ | head` shows items carrying the new dep.

### Step 4: Drop the scoped packages

`npm uninstall` all 26 `@radix-ui/react-*` packages (single command, list
them explicitly from package.json).

**Verify**: `grep -c "@radix-ui/react-" package.json` → `0`; `npx tsc -b` → 0.

### Step 5: Full gate

```bash
npm run lint && npm run registry:build && npm run test && npm run build-storybook
npx http-server storybook-static -p 6006 -s & npx wait-on http://127.0.0.1:6006
npm run test:storybook -- --url http://127.0.0.1:6006
npm run test:visual
```

**Verify**: every command exits 0. `test:visual` must pass UNCHANGED against
the committed `-darwin` baselines — a pixel diff means behavior changed
(STOP).

## Test plan

No new tests: the existing 64 smoke tests + a11y + visual suites are exactly
the characterization net this migration needs (and why plans 003/004 land
first). The visual suite is the strongest signal: identical pixels = identical
runtime behavior.

## Done criteria

- [ ] `grep -rn "@radix-ui" src/ registry.json package.json` → no matches
- [ ] All five gate suites in step 5 pass
- [ ] `git diff registry.json` touches only `dependencies` arrays
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- Step 1 reports any MISSING primitive — the unified package does not cover
  this repo's usage; the migration premise fails.
- Any visual snapshot differs in step 5 — do not update baselines to make it
  pass; the migration must be pixel-identical.
- A component's types do not line up after the mechanical rewrite (e.g. Slot
  composition) after one focused fix attempt per file.
- `radix-ui` resolves to a major that does not match the primitives' current
  behavior contract (check its package.json version and changelog if
  anything is off).

## Maintenance notes

- After this lands, newly vendored upstream shadcn components keep their
  unified imports as-is — that is the payoff.
- Consumers refreshing via registry-refresh.yml will see their installs add
  `radix-ui`; their old scoped packages become orphans in THEIR manifests.
  Consider one line in the next release notes: "you may remove
  @radix-ui/react-* packages no longer referenced."
- Reviewer focus: registry.json diff (consumer-facing) and the Slot rewrites.
