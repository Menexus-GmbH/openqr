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
| `flutter/openqr_flutter/test` | Offline widget, detector and pending-operation regressions |

In each core, look for the same five file stems with the language extension. `types` defines links and results, `policy` snapshots host configuration, `codec` parses and emits links, `handler` guards asynchronous work and `records` verifies envelopes. Each package owns its manifest and lockfile. Generated build output and dependency directories are ignored.

## Matching tests across languages

| Concern | Dart under `dart/openqr/test` | TypeScript under `ts/test` |
|---|---|---|
| Shared vectors | [corpus_test.dart](../dart/openqr/test/corpus_test.dart) | [corpus.test.mjs](../ts/test/corpus.test.mjs) |
| Synthetic policies and adapters | [fixture_host.dart](../dart/openqr/test/fixture_host.dart) | [fixture-host.mjs](../ts/test/fixture-host.mjs) |
| Input and record limits | [boundaries_test.dart](../dart/openqr/test/boundaries_test.dart) | [boundaries.test.mjs](../ts/test/boundaries.test.mjs) |
| Invocation guards | [handler_test.dart](../dart/openqr/test/handler_test.dart) | [handler.test.mjs](../ts/test/handler.test.mjs) |
