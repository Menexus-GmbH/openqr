# Architecture and data flow

The two pure cores implement the same wire contract independently. Flutter depends on the Dart core by relative path. Both cores consume the same JSON vectors in tests only. No runtime bridge synchronizes implementations.

| Direction | Flow |
|---|---|
| Outgoing | Host constructs a typed public link and policy → encode validates kind and fields → canonical HTTPS URL → host share or Flutter view |
| Incoming | Camera, selected image, paste or host deep link → decode under a trusted policy → safe result → host review callback |
| Resolution | Host fetches a bounded candidate set from its configured service → core verifies and selects an envelope → host interprets content and checks current account, eligibility and intent |
| Completion | Host checks cancellation and caller state, gets explicit consent and owns any action → handling outcome → host restores the current caller or discards stale work |

The steps are composable. Decoding never launches a lookup. Record verification is optional and independent of link parsing. The scanner passes a scoped invocation to the callback. It does not automatically call the invocation's typed handler.

## Boundaries to preserve

- Configure origins, supported kinds, wallet validators and legacy adapters outside the payload. Treat even a canonical link as untrusted input.
- Pure package imports require no platform initialization. Keep relay clients, SDK sessions, routing, logging, persistence and signing outside both cores.
- The host owns durable state. No database, server endpoints, environment configuration service or used-code ledger exists here. Public URL paths identify review targets. Preview, GET and scanning must never consume them.
- Only Flutter owns camera lifecycle. Permissions UI, image selection, deep-link registration, localized controls and action confirmation belong to the host.

## Trace a payment reference

Find `purpose-payment` in [links.json](../fixtures/links.json). Both runners build the named policy and decode the synthetic URL to a canonical `payment` link with `paymentId` equal to `invoice_01`. They then encode that link, compare the exact URL and decode it again. This is where the fixture stops.

In a host, [review](features/handling.md) would resolve that ID at a trusted service and check the current caller before presenting terms. A profile with pay intent instead identifies a recipient. Treating those cases alike would lose the payment reference.
