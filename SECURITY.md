# Security Policy

OpenDeck is intended to control a host computer from connected devices. A security flaw could therefore affect the host, its data, or other devices on the network.

## Reporting a vulnerability

**Please do not report exploitable vulnerabilities in public issues.**

Use GitHub's private vulnerability reporting feature if it is enabled for this repository. Otherwise, contact the maintainer privately through the contact details on the GitHub profile.

Include:

- A concise description and potential impact.
- Affected version, commit, operating system, and configuration.
- Reproduction steps or a proof of concept that does not access another person's data.
- Any suggested mitigation.

Please allow the maintainer reasonable time to investigate and prepare a fix before public disclosure. Do not access, modify, or delete data belonging to others while researching a vulnerability.

## Current support status

OpenDeck is in early development. No stable release or formal security-support window is currently declared. Until a release policy is published, use it only in environments you control and do not expose the host control service directly to the public internet.

## Security design priorities

- Explicit device pairing and revocable credentials.
- Authentication and authorization for every control channel.
- Secure transport when traffic leaves the local machine.
- Strict validation of all client-supplied actions and arguments.
- Allowlisted host actions; no unrestricted remote shell.
- Least-privilege host execution.
- Secret-safe logging and storage.
- Dependency and release integrity checks.
