# Account-wide safety and contribution standards

[![License: MIT](https://img.shields.io/badge/license-MIT-026BD2)](LICENSE)

This special repository holds the shared safety policy, contribution guide, and issue templates that apply automatically across all public `Krosebrook` repositories.

## What this sets across every repo

- How to report a security issue privately ([`SECURITY.md`](SECURITY.md))
- How to ask for help or report a bug ([`SUPPORT.md`](SUPPORT.md) and [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/config.yml))
- Community behavior standards ([`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md))

## Under the hood (for developers)

GitHub inherits these files automatically whenever an individual `Krosebrook/*` repository does not define its own local override:

| File | Scope |
| --- | --- |
| [`SECURITY.md`](SECURITY.md) | Coordinated private vulnerability reporting policy and supply-chain baseline |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Checkpoint-driven pull request and verification expectations |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 behavioral standards |
| [`SUPPORT.md`](SUPPORT.md) | Documentation lookup, issue triage routing, and security boundary |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Default pull request verification checklist |
| [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/config.yml) | Structured YAML Issue Forms (`bug_report.yml`, `feature_request.yml`) |

Profile index: [github.com/Krosebrook](https://github.com/Krosebrook) | [krosebrook.github.io](https://krosebrook.github.io)
