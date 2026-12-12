# Project overview

OpenQR lets a host show or recognize a public profile QR and separate references for specific tasks. For example, a profile can lead to recipient review, while a payment reference identifies a particular payment. Neither grants permission to move funds.

| Consumer | Package | Responsibility |
|---|---|---|
| Dart applications including Flutter web | `openqr` | Encode, classify, guard callbacks and verify supplied Nostr events |
| Flutter hosts | `openqr_flutter` | Re-export the core, render a link and capture input |
| Node or web ESM consumers | `@menexus-gmbh/openqr` | Parallel TypeScript core with declarations |

All three are MIT-licensed `0.1.0-draft` libraries. Link v1, fixture schema 1 and package versions evolve independently. Both Pub manifests disable publishing and npm marks its package private. See [status caveats](progress-tracker.md).

Skyzai is the reference host. Other hosts supply explicit trust settings. Account state, permissions, network access, resolving references, consent, settlement and replay prevention belong to the consuming application and its services. There is no runnable application, backend or deployment target here.
