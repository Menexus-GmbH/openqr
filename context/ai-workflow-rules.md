# Working safely in OpenQR

## Before editing

- Run `git status --short --branch` and review existing edits before working. Confirm the authorized scope. Distinguish a package task from a host integration or product decision. Research, migration examples and hypothetical test policies do not authorize feature activation.
- Read [the contract](../SPEC.md), the relevant [feature guide](README.md) and the implementation and tests in both languages for shared behavior.
- Reproduce bugs with synthetic input. Protect raw scans, ticket and pairing URLs, private account details, signing material and callback exceptions from logs, reports, screenshots and fixtures.

## During changes

- Follow the [golden path](code-standards.md). Keep the shared corpus independent of implementation output. Preserve explicit origins, byte bounds, reserved defaults, lifecycle guards and newest-record ordering.
- Leave host I/O, permission prompts, routing and consent to the host. Never auto-act on decode. Keep adapters narrow and retain opaque protocols without parsing their sensitive fields.
- Avoid unrelated lockfile churn, generated files or publication changes. Package checks give no authority to deploy or publish.

## Before reporting

| Change | Checks from [setup](setup-and-commands.md) |
|---|---|
| Documentation only | Check paths, links, commands, sensitive strings and diff scope. Run fixture integrity when describing corpus behavior |
| Shared wire rules, policy, records, handlers or fixtures | Integrity, both core suites, analysis, formatting and Flutter regressions for the re-exported core |
| Flutter only | Widget suite, analysis and formatting |
| TS packaging only | Clean install, npm test including import and consumer checks, format check |

Run `git diff --check` for tracked edits and `git status --short --untracked-files=all` to catch new files. Inspect new documents separately because a plain diff omits them.

Report exact checks run, failures, skipped gates and unverified host behavior. Keep historical validation separate from current results.
