# Plan 006: Stable React keys in the three blocks (drop index-as-key)

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- src/registry/crashoverride/blocks/`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: bug
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

All three composite blocks key list children by array index. These blocks
ship as source into consumer apps where the arrays can be dynamic (filtered
service tables, reordered stats). With index keys, removing or reordering an
item makes React reuse the wrong DOM nodes — mis-attached hover/focus state
and wrong row animations. Keying on the data's natural identity fixes this
with no API change.

## Current state

The three sites (verified at `ec4448c`):

- `src/registry/crashoverride/blocks/service-table.tsx:68`
  ```tsx
  {rows.map((r, i) => (
    <TableRow key={i}>
  ```
  Row type (line 28): `export interface ServiceRow { name: ...; env: ...; status: ...; builds: ... }`
  — `name` is the service identity (rendered as the first cell).

- `src/registry/crashoverride/blocks/service-detail-header.tsx:86-87`
  ```tsx
  {meta.map((m, i) => (
    <Tag key={i} icon={m.icon} label={m.label} value={m.value} />
  ```
  Meta type (line 24): `export interface ServiceMeta { icon?: ...; label: ...; value: ... }`
  — `label` is the natural identity of a meta entry.

- `src/registry/crashoverride/blocks/stat-card-row.tsx:59-60`
  ```tsx
  {stats.map((s, i) => (
    <Card key={i} accent={s.accent} className="gap-3 py-5">
  ```
  Stat type (line 25): `export interface Stat { value: ...; label: ...; delta?: ...; accent?: ... }`
  — `label` is the natural identity of a stat.

Repo conventions that apply: brand components carry behavior tests in
`src/test/blocks/` (e.g. `service-table.test.tsx` asserts row counts and cell
content); comments must not contain em-dashes (brand rule).

## Commands you will need

| Purpose     | Command                                | Expected on success |
|-------------|----------------------------------------|---------------------|
| Block tests | `npx vitest run src/test/blocks/`      | all pass            |
| Typecheck   | `npx tsc -b`                           | exit 0              |
| Lint        | `npm run lint`                         | exit 0              |

## Scope

**In scope**:
- `src/registry/crashoverride/blocks/service-table.tsx`
- `src/registry/crashoverride/blocks/service-detail-header.tsx`
- `src/registry/crashoverride/blocks/stat-card-row.tsx`

**Out of scope**:
- The exported interfaces (`ServiceRow`, `ServiceMeta`, `Stat`) — do NOT add
  an `id` field; that is a breaking API change for consumers and the natural
  keys below make it unnecessary.
- `*.stories.tsx`, `src/test/blocks/*` — no behavior change to assert; only
  touch tests if a verification fails (it should not).
- All of `src/registry/crashoverride/ui/` — a repo-wide `key={i}` sweep found
  index keys only in these three blocks.

## Git workflow

- Branch: `advisor/006-stable-block-keys`
- Conventional commit, e.g. `fix(blocks): key list children by data identity, not index`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: service-table

Change line 68 to key by service name:

```tsx
{rows.map((r) => (
  <TableRow key={r.name}>
```

### Step 2: service-detail-header

```tsx
{meta.map((m) => (
  <Tag key={m.label} icon={m.icon} label={m.label} value={m.value} />
```

### Step 3: stat-card-row

```tsx
{stats.map((s) => (
  <Card key={s.label} accent={s.accent} className="gap-3 py-5">
```

### Step 4: Document the uniqueness expectation

On each of the three interfaces, add one line of JSDoc to the key field, e.g.
on `ServiceRow.name`: `/** Unique within one table; used as the React key. */`
(match existing comment voice; no em-dashes).

**Verify (all steps)**:
`npx tsc -b && npm run lint && npx vitest run src/test/blocks/` → all green;
`grep -rn "key={i}" src/registry/crashoverride/blocks/` → no matches.

## Test plan

Existing block tests must stay green unchanged (they assert rendered content,
not keys — keys are not observable from the DOM). No new tests: a key-identity
regression test would need React internals introspection; the lint rule space
(`react/no-array-index-key`) is noted as deferred in Maintenance.

## Done criteria

- [ ] `grep -rn "key={i}" src/registry/crashoverride/blocks/` → no matches
- [ ] `npx vitest run src/test/blocks/` → all pass, files unchanged
- [ ] `npx tsc -b` and `npm run lint` → exit 0
- [ ] Exported interface shapes unchanged
      (`git diff -- src/registry/crashoverride/blocks/ | grep "^[-+].*interface"` → empty)
- [ ] `git status --porcelain` shows only the three block files
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- The map sites no longer match the excerpts (drift).
- Any existing test fails after the change — keys must not be observable;
  a failure means something else is wrong.
- You are tempted to add `id` fields to the interfaces — that is the
  out-of-scope breaking change; stop and report instead.

## Maintenance notes

- Stories pass distinct labels/names today, so duplicate-key warnings will
  not fire; if a consumer passes duplicate labels React will warn in dev —
  that warning is the designed signal, not a bug here.
- Deferred follow-up: enable `react/no-array-index-key` (eslint-plugin-react)
  to prevent regressions; the repo does not currently include that plugin, so
  adding it is a separate dependency decision.
