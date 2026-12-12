# Supplied Nostr records

[The Dart verifier](../../dart/openqr/lib/src/records.dart) uses dart_nostr. [The TS verifier](../../ts/src/records.ts) uses nostr-tools. The host supplies candidates and the expected author, kind and dTag independently. Skyzai kinds 30301 and 30302 are host-specific profile and payment contracts.

| Envelope field | Validation |
|---|---|
| id, pubkey, sig | Lowercase hex with 64, 64 and 128 characters respectively |
| created_at | Integer seconds from 0 through 8640000000000. Dart exposes createdAt |
| kind | Integer from 0 through 65535 |
| tags | Arrays of strings. Any d tag with matching second element qualifies, including a later match or extra fields |
| content | String up to 64 KiB in UTF-8, preserved verbatim |

1. Validate shape before adaptation. Dart NostrRecord.tryParse alone checks structure. TS copies only envelope fields to exclude caller-provided verification cache state.
2. isVerifiedNostrRecord checks the requested coordinate, recomputed event ID and Schnorr signature. A matching tag alone is insufficient.
3. newestVerifiedRecord skips invalid candidates and returns null if none qualify. compareNostrRecords orders newest first and breaks ties by ascending ID. More than 100 input events including invalid ones fails the whole selection with StateError in Dart or RangeError in TS.
4. Interpret the winning content only after selection. An empty replacement removes old endpoints. Malformed winning JSON must surface a host error. Falling back to an older usable address can revive a revoked destination.

## Handling selection failures

Treat a batch over `maxRecordCount` as a failed lookup. Truncating it could discard a newer replacement. A single oversized content field instead fails shape validation under `maxRecordContentBytes`, so the selector skips that candidate. A null selection means no supplied candidate verified for this coordinate. It says nothing about other relays.

The host handles relay completeness, timeouts, freshness, ownership and domain validation. Test [record vectors](../../fixtures/records.json) through both corpus suites. Include forged content, wrong coordinates, both tie orders and empty or malformed winners. Boundary tests cover size limits and TS cache isolation.
