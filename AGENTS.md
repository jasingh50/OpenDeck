# OpenDeck — Agent Instructions

These instructions apply to automated coding agents and contributors working in this repository.

## First steps

- Inspect the repository before changing anything.
- Read the README, roadmap, package manifests, and relevant project documentation.
- Identify the actual frameworks, runtime versions, build commands, and test commands from the code. Do not assume a stack based on the product vision.
- Preserve existing working behavior and conventions.

## Change discipline

- Make focused, incremental changes.
- Do not perform a broad rewrite or move files into a proposed monorepo structure without a migration plan and tests.
- Do not add dependencies unless they solve a concrete problem; explain material additions.
- Do not fabricate features, test results, compatibility claims, or release status.
- Update documentation alongside behavior changes.

## Security requirements

OpenDeck can trigger actions on a host computer.

- Treat every browser/device request as untrusted.
- Authenticate and authorize control requests.
- Validate action names and arguments against explicit schemas and allowlists.
- Never expose unrestricted shell execution to a browser or remote device.
- Use least privilege for host operations.
- Keep credentials out of source control, logs, screenshots, and test fixtures.
- Make destructive actions explicit and require confirmation where appropriate.
- Do not weaken authentication, TLS, pairing, or authorization to make a test pass.

## Quality requirements

- Add tests for new behavior and regressions.
- Run the relevant formatter, linter, type checker, tests, and production build when available.
- Report exactly which checks were run and their outcomes.
- If a check cannot run in the available environment, state why rather than claiming success.

## Pull requests

Explain the problem, implementation, security implications, tests, and any follow-up work. Keep each pull request reviewable and scoped to a coherent change.
