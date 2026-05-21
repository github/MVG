# Review Bench

A reproducible, open benchmark for evaluating AI code review systems against real-world pull requests.

## Overview

Review Bench produces a **golden set** of classified findings (TP/FP with severity and category) for each PR in the corpus, then evaluates candidate review agents by matching their output against the golden set and scoring precision and recall.

For the full evaluation methodology, see [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md).

## Governance

This project is governed under [Minimum Viable Governance (MVG)](https://github.com/github/MVG):

- [Charter](org-docs/CHARTER.md) — mission and steering committee structure
- [Steering Committee](org-docs/STEERING-COMMITTEE.md) — current members
- [Code of Conduct](org-docs/CODE-OF-CONDUCT.md)
- [Contributing](project-docs/CONTRIBUTING.md) — how to participate
- [Maintainers](project-docs/MAINTAINERS.md)
- [Project Governance](project-docs/GOVERNANCE.md)

## License

[MIT](LICENSE)
