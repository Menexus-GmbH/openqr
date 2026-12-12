# Progress and known limitations

| Date | Evidence | Status |
|---|---|---|
| 2026-10-26 | [Draft changelog](../CHANGELOG.md), commit 04bed31 | Contract, shared vectors, both pure packages, Flutter widgets and migration plan present |
| 2026-10-28 | Commit d76a49a and [change report](../docs/changes/openqrpkg-fix1-1027.md) | Fixed detector errors losing their held state during pending capture or host completion. Preserve both regression suites |
| 2026-12-12 | Pack added in 4cabd51 against runtime d76a49a | [Full context review](REVIEW-2026-12-12.md) covers the pack and current checks |

## Open or unverified as of 2026-12-12

- [Host rollout](../MIGRATION.md) remains unverified here. The spec lists native general scan-to-profile review first and anonymous web profile/Pay second. Verify devices, app links, permissions, account switches and cancellation in the consuming host.
- Request and pairing resolvers, expiry, replay protection and consent remain host qualification work. Both kinds default off. Publication eligibility and external release status are unverified.
- The contract excludes foreign emission. Both encoders receive a link without its source. See [the foreign identity caveat](features/links.md) before using decoded targets for display.

## Reading older documents

The root README describes a local-only snapshot with no remote. This checkout has an origin remote. The fixture README refers to future core suites, but both already run the shared JSON. Use the [source map](folder-structure.md) and current manifests and locks for checkout facts. Historical host inventory and validation counts describe their recorded revisions only.
