# Public links and compatibility

Follow [Dart decode](../../dart/openqr/lib/src/codec.dart) and [TS decode](../../ts/src/codec.ts) alongside [Dart policy](../../dart/openqr/lib/src/policy.dart) and [TS policy](../../ts/src/policy.ts).

1. Construct OpenQrPolicy from trusted host settings. The canonical origin is always accepted. Add only exact HTTPS origins without credentials, wildcard hosts, nondefault ports, query, fragment or non-root paths. Additional origins classify as compatible. Supplying enabledKinds replaces the defaults.
2. Count UTF-8 bytes before trimming (maximum 4096). Reject failed text round trips, empty input and remaining controls. JSON-looking input beginning with an opening brace goes straight to legacy handling. For URLs check raw escapes, userinfo, dot segments and encoded separators before URL normalization.
3. Reject private identifiers. Classify WalletConnect and Skyzai Connect schemes opaquely. For known web links check origin, version, fragment, duplicate keys and path-specific fields. Duplicate or unknown versions are unsupported. Do not retry rejected known links with a permissive parser.
4. Validate the [target](../data-model.md). Identity needs a lowercase checksummed npub that round-trips to a 32-byte public key. For identity, one terminal slash or an allowed analytics query gives compatible input. Under the default policy even `v=1` is outside the identity allowlist. Other known non-wallet purpose paths accept an omitted version as compatible and reject extra query keys. Default analytics names are utm_source, utm_medium and utm_campaign. Opaque IDs match `[A-Za-z0-9_-]{1,128}` as one decoded segment.
5. Encode only enabled, valid targets under the canonical origin. Check identity key agreement and the final byte limit. Refusals throw FormatException in Dart or TypeError in TS for ordinary invalid typed targets.

## Special cases

- A bare or nostr-prefixed npub is foreign. The Skyzai profile scheme is compatible. Bare or hedera-prefixed account candidates need host checksum and ledger validation.
- WalletAddress is enabled with an empty wallet registry. A v1 wallet URL needs chain, network and type plus an address accepted by the chain validator. Check optional assets against the configured set. Never infer mainnet. Unversioned wallet URLs go through legacy handling.
- The optional `legacyAdapter` receives trimmed text. Return `null` for no match. For a recognized mapping the core forces compatible source and checks enabled kinds, leaving field validation to the adapter. The old payment scheme requires an adapter. The [fixture hosts](../folder-structure.md) demonstrate test mappings only.
- Keep wallet validators and adapters synchronous and side-effect free. Some exceptions escape decode. Handle failures locally without exposing the input.

## Foreign identity caveat

The [contract](../../SPEC.md) excludes foreign emission. Decoding a valid bare npub yields a foreign result whose inner identity has the same fields as a profile from a trusted origin. Both encoders validate the inner fields alone. Check the result source before passing a link to encode or OpenQrView. Never automatically reissue a foreign identity under the host origin.

Run [Dart corpus](../../dart/openqr/test/corpus_test.dart) and [TS corpus](../../ts/test/corpus.test.mjs) for complete results, exact canonical strings, round trips and encoding refusals. [Dart boundaries](../../dart/openqr/test/boundaries_test.dart) and [TS boundaries](../../ts/test/boundaries.test.mjs) exercise malformed text, trust and legacy fallback.
