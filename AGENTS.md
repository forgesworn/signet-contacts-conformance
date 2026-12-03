# signet-contacts-conformance

Language-neutral conformance vectors for the signet-contacts v2 wire: capability-scoped pairing, per-grant encrypted projections, proposals, contact exchange and app introductions. Ports in other languages load the JSON files and must fail on any mismatch. The vectors are generated from the TypeScript reference implementation and checked against it in CI. Treat everything under `vectors/` as generated output. It needs Node.js 24 or later (`engines`; CI pins Node 24 because the invite relay cases depend on the runtime's WHATWG URL behaviour) and a built checkout of the reference implementation. No network, no money, no account.

## Build & Test

| Command | Purpose |
|---------|---------|
| `npm ci && npm run build` | Run in the reference checkout (not here) to build it, as CI does |
| `npm run generate` | Rewrite `vectors/` from the reference (`node scripts/generate.mjs`) |
| `npm run check` | Fail if any vector would change; writes nothing (`node scripts/generate.mjs --check`) |
| `SIGNET_CONTACTS_DIR=<dir> npm run check` | Check against a reference checkout in another location |

This repository has no dependencies, no lint script and no other test script. The reference checkout is looked for in a sibling directory named after the reference package (see "Regenerating" in the README) unless `SIGNET_CONTACTS_DIR` names another path; it needs `dist/index.js` and its own `node_modules`.

## Structure

```
vectors/*.json         upstream frozen vectors, copied verbatim from the reference
vectors/cases/*.json   generated edge cases (input plus the reference's exact result)
vectors/manifest.json  reference commit and version, Node version, SHA-256 of every file
scripts/generate.mjs   generator and --check mode
docs/PORTING.md        where ports commonly diverge
docs/NEXT-STEPS.md     current state, open decisions, findings
.github/workflows/     ci.yml, sync.yml, notify-ports.yml
```

## Conventions

- British English in prose.
- Every file uses `\uXXXX` escapes for anything outside printable ASCII so no invisible character can hide in a diff.
- Case files share one shape: `description`, top-level fixtures, and a `cases` array of `name`, input and `expected`.
- Upstream file names such as `proposal.v1.json` are copied verbatim; the `v1` is a message format version, not a legacy marker.

## Key Files

| File | Purpose |
|------|---------|
| `scripts/generate.mjs` | Builds every case from the reference and compares with files here |
| `vectors/manifest.json` | Provenance and per-file hashes; ports and tests read it |
| `docs/PORTING.md` | Pitfalls for porting (JSON number handling, URL normalisation, and others) |
| `.github/workflows/sync.yml` | Regenerates vectors and opens a sync pull request |
| `.github/workflows/ci.yml` | Fails when vectors no longer match the reference |

## Common Pitfalls

- Do not hand-edit anything in `vectors/`. Regenerate with `npm run generate`; a hand edit fails `npm run check` and CI.
- `npm run check` passes only against the reference commit recorded in `manifest.json`, or one that changes no vector.
- Do not run `generate` on a Node version other than 24; the invite cases differ between Node 22 and 24.
- Downstream ports hash these files. Changing a vector is a compatibility event for every port.
- The `notify-ports.yml` and `sync.yml` workflows use repository secrets. Do not alter their token handling.
