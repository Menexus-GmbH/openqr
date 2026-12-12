# Setup and checks

Keep the checkout intact for relative fixture reads and the Flutter path dependency. Use Git and network access for initial dependency resolution. No repository-specific environment variables, credentials, emulator or live services are required by the test logic. No tracked CI workflow, root build script or deployment job defines additional gates.

| Working directory | Toolchain and dependencies |
|---|---|
| `dart/openqr` | Manifest allows Dart 3.8 to below 4. The checked-in lock needs at least 3.11. Git-pinned dart_nostr supplies Nostr primitives |
| `flutter/openqr_flutter` | Manifest floors are Flutter 3.29 and Dart 3.8. The lock needs Flutter 3.44 and Dart 3.12 or newer within Dart 3. Uses mobile_scanner and Git-pinned pretty_qr_code |
| `ts` | Node ≥20.19 and npm. nostr-tools 2.25.2, TypeScript 5.9.3 and Prettier 3.6.2 |

Check installed versions with `node --version`, `npm --version`, `dart --version` and `flutter --version` for the packages in scope. To reproduce both Pub locks with one toolchain, use Flutter ≥3.44 with bundled Dart ≥3.12 and below 4. Check that the shell resolves the intended Dart SDK before changing dependencies. See the [Dart lock](../dart/openqr/pubspec.lock), [Flutter lock](../flutter/openqr_flutter/pubspec.lock) and [npm scripts](../ts/package.json).

A Flutter consumer must reconcile the Git forks at its own Pub root. The widget package's web_socket_channel override does not propagate. See [migration step 1](../MIGRATION.md).

## Local gates

Run each block from the indicated directory. Start at the repository root for fixture shape, hash and ordering checks. This check alone cannot establish signature verification or codec parity.

```sh
node --test fixtures/integrity.test.mjs
```

In `dart/openqr` run

```sh
dart pub get
dart test
dart analyze
```

In `flutter/openqr_flutter` run

```sh
flutter pub get
flutter test
flutter analyze
```

For the stricter [recorded validation](../docs/changes/openqrpkg-fix1-1027.md), run both checks in each Dart and Flutter package after resolution.

```sh
dart --suppress-analytics analyze --fatal-infos
dart --suppress-analytics format --output=none --set-exit-if-changed lib test
```

In `ts` run

```sh
npm ci --ignore-scripts
npm test
npm run format:check
```

For a focused corpus rerun after dependency resolution, use `dart test test/corpus_test.dart` in `dart/openqr` and `npm run build && node --test test/corpus.test.mjs` in `ts`. The Node tests import the built package, so stale output can mask source changes.

The test script runs `npm run build` (ES2022 ESM and declarations into the ignored dist directory), `npm run typecheck` (consumer types) and Node tests in sequence. The build can run independently. Dart and Flutter ship library sources with no standalone application build or run command. Review unexpected lockfile changes before including them.
