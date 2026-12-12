# OpenQR onboarding

1. Start with [project scope](project-overview.md) and [working rules](ai-workflow-rules.md). Identify the package and who owns the requested behavior.
2. Trace one example through [the architecture](architecture-context.md). Use the [source map](folder-structure.md) to open the matching implementation and tests.
3. Pick a task below. Compare the [wire contract](../SPEC.md) with the [API tables](data-model.md). Record disagreements with a synthetic example before changing expectations.
4. Follow [the change checklist](code-standards.md) and run the applicable [local checks](setup-and-commands.md). The root fixture check needs only Node.

| Task | Read next | Check first |
|---|---|---|
| Change a path, origin, wallet or adapter | [Link codec](features/links.md) | Both corpus and boundary suites |
| Verify a signed replacement | [Records](features/records.md) | Verification and selection vectors |
| Change review, cancellation or account handling | [Host callbacks](features/handling.md) | Both handler suites and pending Flutter reviews |
| Change capture, retry or display | [Flutter widgets](features/flutter.md) | Widget and detector regressions |
| Investigate a parity failure | [Fixture conventions](../fixtures/README.md) | Same case ID and policy in both runners |
| Plan host adoption | [Migration](../MIGRATION.md) and [status](progress-tracker.md) | Native review first, then public web. App paths refer to another checkout |

See the [December review](REVIEW-2026-12-12.md) for documentation changes and unresolved questions. Paths in prose start at the repository root unless a package directory is given.
