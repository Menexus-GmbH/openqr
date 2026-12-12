# Public API and wire model

Use the [Dart exports](../dart/openqr/lib/openqr.dart) or [TypeScript exports](../ts/src/index.ts). There is no storage schema or HTTP API. The following routes are relative to the configured canonical origin, default `https://skyzai.com`.

| Emitted path | Kind | Dart class and payload |
|---|---|---|
| `/<npub>` | identity | IdentityLink with npub, publicKeyHex and profile intent |
| `/<npub>/payment` | identity | IdentityLink with pay intent |
| `/pay/<paymentId>` | payment | PaymentLink with paymentId |
| `/request/<requestId>` | walletRequest | WalletRequestLink with requestId, disabled by default |
| `/booking/<sessionId>` | bookingSession | BookingSessionLink with sessionId for handoff |
| `/bookings/<bookingId>` | booking | BookingLink with bookingId for lookup |
| `/verify/<ticketRef>` | ticket | TicketLink with ticketRef |
| `/connect/<pairingId>` | pairing | PairingLink with pairingId, disabled by default |
| `/wallet/<address>` | walletAddress | WalletAddressLink with address, chain, network, walletType and optional asset |

Identity emits no query. The implementations emit `v=1` on every other path, including booking sessions and tickets where the spec permits omission. Wallet adds chain, network, type and optional asset in that order. TypeScript discriminates links by kind. Compare [Dart types](../dart/openqr/lib/src/types.dart) and [TS types](../ts/src/types.ts).

| Operation | Dart | TypeScript |
|---|---|---|
| Parse | `decode(raw, policy: policy)` | `decode(raw, policy)` |
| Emit | `encode(link, policy: policy)` returns Uri | `encode(link, policy)` returns string |
| Verify one or select newest | Named kind, publicKeyHex and dTag after event or iterable | Second argument OpenQrExpectedRecord after event or array |
| Dispatch review | `invocation.run(link, handler)` returns Future | Same call returns Promise |

OpenQrDecode has four cases. Recognized carries a link and source (canonical, compatible or foreign). Legacy contains a protocol only. Invalid reports a reason such as malformed, untrustedOrigin, inputTooLong or secretMaterial. Unsupported covers unsupportedVersion, unknownKind, disabledKind or unsupportedWallet. TS uses lowercase status strings. In JSON and TS, omit an absent `asset`. A foreign Hedera candidate explicitly carries `null` for both `network` and `walletType`. Dart uses nullable fields and omits an absent asset in `toJson()`.

Keep the recognized wrapper until the host has checked `source`. Only the wrapper carries origin classification. Both `encode` and `invocation.run` receive the inner link alone. See [link compatibility](features/links.md) for the foreign identity caveat.

See [records](features/records.md) for the envelope fields and [handling](features/handling.md) for callback results.
