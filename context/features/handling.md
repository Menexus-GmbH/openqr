# Host review and cancellation

[Dart handler](../../dart/openqr/lib/src/handler.dart) and [TS handler](../../ts/src/handler.ts) expose a short-lived OpenQrInvocation. The host captures current account, caller and operation revisions in isCurrent and supplies isCancelled. The payload cannot choose these functions.

- Choose general, pay, network, connect, bookingCheck, ticketCheck or walletConnect from the caller. Context can change how a bare profile is reviewed. Explicit pay intent and purpose-specific targets retain their meaning. The host enforces event, partner and owner constraints.
- Narrow to a recognized link before calling run. The invocation checks interruption before dispatch and again after successful completion. Obsolete takes precedence over cancelled. Exceptions propagate to the caller.
- Inside the callback, recheck interruption after each await and before navigation, effects or restoring a draft. The outer guard cannot undo effects already dispatched. Resolve trusted references, recheck eligibility and require confirmation. Services own expiry, idempotency and atomic consumption.
- Return handled for review accepted, cancelled for abandoned review, obsolete for a changed scope or unsupported for no continuation. Handled proves no settlement, admission or grant.

Use [Dart handler tests](../../dart/openqr/test/handler_test.dart) and [TS handler tests](../../ts/test/handler.test.mjs). For pending review under account or caller changes also run [Flutter widget tests](../../flutter/openqr_flutter/test/widgets_test.dart).
