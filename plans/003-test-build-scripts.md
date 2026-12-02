# Plan 003: Unit-test the two build-critical scripts (token materializer, registry versioner)

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md`.
>
> **Drift check (run first)**: `git diff --stat ec4448c..HEAD -- scripts/ src/test/scripts/`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: M
- **Risk**: MED (the refactor touches the script whose byte-identical output a CI gate depends on)
- **Depends on**: none (lands cleaner after 001)
- **Category**: tests
- **Planned at**: commit `ec4448c`, 2026-06-11

## Why this matters

`scripts/build-theme-tokens.mjs` and `scripts/version-registry.mjs` ARE the
product pipeline: one materializes the brand token CSS every component is
themed by, the other writes the versioned registry paths consumers pin to.
Both have zero tests. A silent bug in layer ordering or version copying
corrupts what gets published to GitHub Pages. The existing
`registry-build.test.ts` checks one output file only; it would not catch a
reordered token layer or a versioned dir missing files.

## Current state

- `scripts/build-theme-tokens.mjs` (61 lines) — reads
  `node_modules/@crashoverride/brand-tokens/tokens/{colors,spacing,typography,semantic,base}.css`
  in the hardcoded `ORDER` array (line 37), normalizes CRLF→LF (line 54),
  prepends a version header (lines 43-46), writes
  `src/registry/crashoverride/theme/tokens.css`. Key excerpt (lines 37-56):

```js
const ORDER = ["colors", "spacing", "typography", "semantic", "base"];

const { version } = JSON.parse(
  readFileSync(join(pkgRoot, "package.json"), "utf8"),
);

const header =
  "/* Generated from @crashoverride/brand-tokens@" +
  version +
  " by scripts/build-theme-tokens.mjs. Do not edit. */\n";

const layers = ORDER.map((name) =>
  readFileSync(join(tokensDir, name + ".css"), "utf8"),
);

const body = layers.map((css) => css.replace(/\r\n/g, "\n")).join("");

writeFileSync(outFile, header + body, "utf8");
```

  Its header comment states the contract: "Output is deterministic ...
  Re-running on the same package version produces a byte-identical file,
  which the CI staleness gate relies on."

- `scripts/version-registry.mjs` (88 lines) — reads `major` from
  `registry-version.json` (validates positive integer, exits 1 otherwise,
  lines 40-45), reads top-level `public/r/*.json` (exits 1 if dir missing or
  empty, lines 51-74), copies each into `public/r/v{major}/` (lines 78-83).
- `src/test/` contains no `scripts/` directory; `grep -rn "build-theme-tokens\|version-registry" src/test/` → no matches.
- Test conventions: vitest, files under `src/test/**`, see
  `src/test/registry-build.test.ts` for a node:fs-based test and
  `src/test/blocks/service-table.test.tsx` for assertion style.
  `tsconfig.app.json` excludes `src/test` (tests are typechecked by vitest's
  pipeline, not the app build).
- CI staleness gate (`.github/workflows/ci.yml:27-28`):
  `git diff --exit-code src/registry/crashoverride/theme/tokens.css` after
  `npm run registry:build`.

## Commands you will need

| Purpose        | Command                                  | Expected on success |
|----------------|------------------------------------------|---------------------|
| Install        | `npm ci`                                 | exit 0              |
| Single test    | `npx vitest run src/test/scripts/`       | all pass            |
| Full pipeline  | `npm run registry:build`                 | exit 0              |
| Staleness gate | `git diff --exit-code src/registry/crashoverride/theme/tokens.css` | exit 0 (byte-identical) |
| All tests      | `npm run test`                           | all pass            |

## Scope

**In scope** (the only files you should create/modify):
- `scripts/build-theme-tokens.mjs` (refactor: extract pure function, same behavior)
- `scripts/version-registry.mjs` (refactor: extract pure function, same behavior)
- `src/test/scripts/build-theme-tokens.test.ts` (create)
- `src/test/scripts/version-registry.test.ts` (create)

**Out of scope** (do NOT touch):
- `src/registry/crashoverride/theme/tokens.css` — generated; if your refactor
  changes one byte of it, the refactor is wrong (see STOP conditions).
- `registry.json`, `registry-version.json`, `.github/workflows/ci.yml`.
- `src/test/registry-build.test.ts` — plan 004 owns it.

## Git workflow

- Branch: `advisor/003-test-build-scripts`
- Conventional commits, e.g. `test(scripts): unit-test token materializer and registry versioner`
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Make `build-theme-tokens.mjs` importable

Refactor to export a pure function while keeping the CLI behavior identical:

```js
export function materializeTokens(pkgRoot) {
  const tokensDir = join(pkgRoot, "tokens");
  const { version } = JSON.parse(
    readFileSync(join(pkgRoot, "package.json"), "utf8"),
  );
  const header = /* same string-building as today */;
  const layers = ORDER.map((name) =>
    readFileSync(join(tokensDir, name + ".css"), "utf8"),
  );
  const body = layers.map((css) => css.replace(/\r\n/g, "\n")).join("");
  return { css: header + body, version };
}
```

Keep `ORDER` and its comment unchanged. At the bottom, guard the side effect
so importing the module does not write files:

```js
if (process.argv[1] === fileURLToPath(import.meta.url)) {
  const { css, version } = materializeTokens(defaultPkgRoot);
  writeFileSync(outFile, css, "utf8");
  process.stdout.write("Wrote " + outFile + " from brand-tokens@" + version + "\n");
}
```

**Verify**:
`npm run theme:build && git diff --exit-code src/registry/crashoverride/theme/tokens.css`
→ exit 0 (output byte-identical to the committed file).

### Step 2: Make `version-registry.mjs` importable

Same pattern: export `versionRegistry(repoRoot)` that performs the
validate/read/copy and **throws** `Error` with the current stderr messages
instead of calling `process.exit(1)`; the CLI guard catches, prints, and
exits 1. Return `{ major, count }` on success.

**Verify**: `npm run registry:build` → exit 0, last line matches
`Versioned <N> files -> public/r/v1/ (major=1)`.

### Step 3: Write `src/test/scripts/build-theme-tokens.test.ts`

Use vitest + `node:fs` `mkdtempSync(join(tmpdir(), "tokens-"))` to build a
fake package root with `package.json` (`{"version": "9.9.9"}`) and
`tokens/{colors,spacing,typography,semantic,base}.css` fixtures. Cases:

1. Happy path: output starts with the exact header line containing `@9.9.9`,
   then the five layers concatenated in `ORDER` (give each fixture a unique
   marker comment and assert order of `indexOf` positions).
2. CRLF normalization: a fixture written with `\r\n` produces output with no
   `\r`.
3. Missing layer: delete `semantic.css` → function throws (ENOENT).
4. Determinism: two calls return identical strings.

Clean up temp dirs in `afterEach`.

**Verify**: `npx vitest run src/test/scripts/build-theme-tokens.test.ts` → 4 pass.

### Step 4: Write `src/test/scripts/version-registry.test.ts`

Temp repo root with `registry-version.json` and `public/r/*.json` fixtures.
Cases:

1. Happy path: 3 fixture JSON files copied into `public/r/v2/` (major=2),
   returns `{ major: 2, count: 3 }`; contents byte-equal to sources.
2. Skips subdirectories: pre-create `public/r/v1/old.json`; it is not copied
   into `v2/` and not counted.
3. Missing `public/r` → throws with message containing `does not exist`.
4. Empty `public/r` → throws with message containing `No *.json files`.
5. Invalid major (`0`, `1.5`, `"2"`) → throws with message containing
   `positive integer`.

**Verify**: `npx vitest run src/test/scripts/version-registry.test.ts` → 5 pass.

### Step 5: Full gate

**Verify**: `npm run registry:build && git diff --exit-code src/registry/crashoverride/theme/tokens.css && npm run test`
→ all exit 0; total test count increased by 9.

## Test plan

Covered by steps 3-4 (9 new cases). Structural pattern:
`src/test/registry-build.test.ts` (plain node:fs + vitest, no JSX).

## Done criteria

Machine-checkable. ALL must hold:

- [ ] `npm run test` exits 0 with 9 new passing tests under `src/test/scripts/`
- [ ] `git diff --exit-code src/registry/crashoverride/theme/tokens.css` after
      `npm run registry:build` → exit 0
- [ ] `node scripts/build-theme-tokens.mjs` still prints `Wrote ... from brand-tokens@...`
- [ ] `node scripts/version-registry.mjs` (after a registry build) still prints
      `Versioned ... (major=1)`
- [ ] `git status --porcelain` shows only the four in-scope files
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- After step 1, the staleness gate fails (tokens.css changed by even one
  byte): your refactor altered output. Revert and re-read the original.
- The scripts at the cited lines no longer match the excerpts (drift).
- vitest cannot import `.mjs` from a `.ts` test file in this setup after one
  reasonable config attempt — report the error rather than reshaping the
  vitest config.

## Maintenance notes

- These tests freeze the brand-tokens package CONTRACT (five named layer
  files + package.json version). If brand-visual renames or adds a layer,
  `ORDER` and these tests change together — that is the point.
- Reviewer: scrutinize step 1 for accidental behavior change; the diff of
  generated tokens.css must be empty.
- Deferred: testing the `shadcn build` step itself (external CLI, covered by
  plan 004's output validation instead).
