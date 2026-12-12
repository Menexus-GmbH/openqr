# Code standards and golden path

Use sealed Dart variants and exhaustive switches, readonly TS discriminated unions and strict NodeNext imports with explicit .js extensions. Keep optional properties precise under exactOptionalPropertyTypes. See [TS compiler settings](../ts/tsconfig.json), [Dart lints](../dart/openqr/analysis_options.yaml) and [Flutter lints](../flutter/openqr_flutter/analysis_options.yaml). Use the nonwriting format checks in [setup](setup-and-commands.md). The npm script `format` rewrites files.

Snapshot host configuration and nested collections. Return finite public outcomes on decode, refuse unsafe encoding and keep exception content out of UI diagnostics. Keep native lifecycle code in Flutter. Avoid introducing side effects at import time.

## Golden path for a wire change

1. Identify the approved behavior in [SPEC.md](../SPEC.md). Decide whether the case is decoder-only compatibility, canonical output or a host adapter. Document approved contract changes before changing expectations.
2. Follow [fixture conventions](../fixtures/README.md) for synthetic, uniquely named vectors in the shared JSON. For links include policy, raw text, full expected result and canonicalUrl when applicable. Add encodeRejectCases and adversarial variants. For records provide explicit verification and selection expectations. Never derive expected output from the implementation under test.
3. Run the same case ID in [both corpus runners](folder-structure.md). If results differ, compare the policy and adapter first, then the full result, exact URL and round trip. Rebuild TS before testing its package exports. Update [Dart fixture host](../dart/openqr/test/fixture_host.dart) and [TS fixture host](../ts/test/fixture-host.mjs) only when test policy or model construction changes.
4. Update both cores together. For a new link, trace types, policy defaults, validation, decode dispatch, path emission and public exports. Preserve existing issued forms and keep new capabilities gated by the agreed host contract.
5. Check [TS consumer types](../ts/test/types.ts), [import isolation](../ts/test/import.test.mjs), boundary tests and Flutter dispatch. For widget-only fixes reproduce delayed completion and lifecycle races in widget tests.
6. Run [the relevant gates](setup-and-commands.md). Review public docs, migration implications and the tracker against actual behavior.
