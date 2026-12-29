# Orbit AI Serving

Orbit AI Serving is an unimplemented pre-alpha package scaffold.

## Scope

The intended responsibility is integration with AI inference serving systems. The current package
does not define endpoint, routing, batching, concurrency, health, or deployment contracts and does
not provide a serving adapter.

## Architecture

See [the architecture guide](docs/architecture.md) for current implementation status and deferred
work.

## Status

This repository is in pre-alpha development. Its only runtime export is `__version__`; it provides
no inference-serving behavior and should not be selected as a serving integration.

## Installation

The development environment supports Python 3.11 through 3.14. This repository has no serving
runtime to install. To work on the scaffold, install its development extra from this repository:

```bash
python -m pip install -e '.[dev]'
```

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [development guide](docs/development.md) before
making changes. Use deterministic local tests by default. Provider calls, model downloads, paid
APIs, and external services must remain opt-in.

## Security and license

Report vulnerabilities using [SECURITY.md](SECURITY.md). This project is licensed under Apache-2.0; see [LICENSE](LICENSE).
