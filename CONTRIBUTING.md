# Contributing to OpenDeck

Thanks for your interest in improving OpenDeck.

OpenDeck is under active development. The architecture and interfaces may change, so please discuss substantial changes before investing time in a large implementation.

## Before you start

1. Read the project README and roadmap.
2. Search existing issues and pull requests to avoid duplicate work.
3. For a substantial feature, open an issue describing the problem and proposed approach.
4. Never include credentials, access tokens, private keys, personal data, or production configuration in a commit.

## Development workflow

1. Fork the repository and create a focused branch from `main`.
2. Keep changes small and scoped to one concern.
3. Follow the conventions already present in the affected package. Do not introduce a new framework or dependency without explaining why it is needed.
4. Add or update tests when behavior changes.
5. Run the checks documented by the project before opening a pull request.
6. Update documentation when setup, configuration, security behavior, or user-facing behavior changes.

## Pull requests

A good pull request includes:

- A clear description of the problem and solution.
- Linked issue, when applicable.
- Screenshots or a short recording for UI changes.
- Tests and the exact commands used to run them.
- Notes about compatibility, migration, permissions, and security implications.

Do not claim checks passed unless you ran them. Mark unfinished work clearly.

## Code and security expectations

- Prefer readable, maintainable code over clever abstractions.
- Validate data at trust boundaries.
- Treat browser/device clients as untrusted.
- Do not expose arbitrary shell execution to remote clients.
- Avoid logging secrets or sensitive user data.
- Request the minimum permissions needed for a feature.

By contributing, you agree that your contributions are provided under the repository's MIT license, unless a different agreement is explicitly stated.
