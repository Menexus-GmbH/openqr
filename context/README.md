# OpenQR onboarding

Start here for the package layout at `d76a49a`. Paths in prose are relative to the repository root unless a package directory is specified.

1. Read [scope and status](project-overview.md) and [agent rules](ai-workflow-rules.md) before editing.
2. Follow [the data flow](architecture-context.md), locate files in [the tree](folder-structure.md) and check [the public API](data-model.md).
3. Read the relevant feature guide below alongside [the v1 contract](../SPEC.md) and [fixture conventions](../fixtures/README.md).
4. Use [the change pattern](code-standards.md) and [setup and checks](setup-and-commands.md). Consult [the dated tracker](progress-tracker.md) for unresolved work.

| Task | Guide |
|---|---|
| Add a path, wallet policy or compatibility case | [Link codec](features/links.md) |
| Review a supplied signed event or replacement | [Records](features/records.md) |
| Integrate review, cancellation or account changes | [Host callbacks](features/handling.md) |
| Change capture, retry, QR appearance or accessibility | [Flutter widgets](features/flutter.md) |

For host adoption read [MIGRATION.md](../MIGRATION.md). Its app paths refer to a separate checkout. The specification defines wire behavior. If tests or code disagree, record a minimal synthetic case and flag the discrepancy.
