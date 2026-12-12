# Flutter capture and rendering

[OpenQrScanner](../../flutter/openqr_flutter/lib/src/scanner.dart) takes policy, invocation, onDecoded and a builder. Keep the supplied preview mounted. Keep policy and invocation instances stable across rebuilds. Replacing either invalidates the current generation and holds capture as obsolete.

## One capture at a time

- QR-only camera detection takes the first nonempty value. The host can also call submitText or analyzeImage with a chosen file path. The host owns gallery access and permission controls.
- The shared processing path ignores background, busy and held submissions. It holds capture, serializes camera stop, checks generation and interruption around input reads, then decodes once.
- Optional onLegacy receives protocol, original raw text and scoped invocation only for a Legacy result. Treat this text as transient and sensitive. Otherwise onDecoded receives the full safe result, including invalid or unsupported cases. Both callbacks return a handling outcome.
- Backgrounding increments the generation and pauses. Disposal invalidates work and queues camera cleanup. A detector error invalidates even a pending read or callback and holds error until retry. A late result cannot overwrite that state.
- A cancelled callback can release the hold if the scanner itself was not cancelled. Explicit cancel holds capture. Retry waits for user initiation and is ignored while busy. Surface permissionDenied, unavailable, noCode and error locally without exception details.

## Display

[OpenQrView](../../flutter/openqr_flutter/lib/src/view.dart) encodes a typed target, defaults to size 256 and uses black squares on white, four quiet modules and error correction H. Supply semanticLabel and a safe errorBuilder. A selectable URL appears below the image. Invalid dimensions, failed encoding or QR construction use the fallback. A valid URL can still exceed QR capacity.

Run [widget tests](../../flutter/openqr_flutter/test/widgets_test.dart), [detector errors](../../flutter/openqr_flutter/test/review_detection_error_test.dart) and [errors during capture](../../flutter/openqr_flutter/test/review_error_during_capture_test.dart). Physical camera behavior, platform permissions and OS link routing require separate host verification.
