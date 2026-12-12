# Source map

| Root path | Start here |
|---|---|
| `SPEC.md`, `MIGRATION.md`, `CHANGELOG.md` | Normative contract, host adoption plan and draft history |
| `docs/changes/openqrpkg-fix1-1027.md` | Historical validation and detector fixes. Linked receipts outside the repository may be unavailable in a clone |
| `fixtures/links.json`, `fixtures/records.json` | Shared inputs and expected results |
| `fixtures/integrity.test.mjs` | Dependency-free corpus consistency tests |
| `dart/openqr/lib/openqr.dart` | Core exports from `dart/openqr/lib/src` |
| `ts/src/index.ts` | ESM exports from `ts/src` |
| `flutter/openqr_flutter/lib/openqr_flutter.dart` | Core re-export plus scanner and view from `flutter/openqr_flutter/lib/src` |
| `dart/openqr/test`, `ts/test` | Corpus runners, fixture hosts, boundary and invocation tests. TS also checks imports and consumer types |
| `flutter/openqr_flutter/test` | Offline widget, detector and pending-operation regressions |

In each core, look for the same five file stems with the language extension. `types` defines links and results, `policy` snapshots host configuration, `codec` parses and emits links, `handler` guards asynchronous work and `records` verifies envelopes. Each package owns its manifest and lockfile. Generated build output and dependency directories are ignored.
