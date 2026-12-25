# OpenDeck

### Your Devices. Your Controls. Your Deck.

OpenDeck is an open-source project exploring how to turn any browser-enabled device into a customizable control deck for a computer.

The goal is to let people use a phone, tablet, laptop, or another browser-enabled device to trigger useful actions on a host computer through a self-hosted, local-first experience.

> **Project status: early development.** This repository is being prepared for active development. The current implementation, supported platforms, setup steps, and available features must be verified against the source code before being described as supported.

## Why OpenDeck?

Dedicated control hardware can be expensive or tied to a particular ecosystem. OpenDeck aims to make customizable control accessible using devices people already own.

## Product direction

The project is exploring:

- A customizable button grid, pages, and profiles.
- System volume and media playback controls.
- Application launching through explicitly configured actions.
- System monitoring widgets.
- Keyboard shortcuts and multi-step macros.
- Secure pairing for multiple browser-enabled devices.
- An extensible integration/plugin model.
- Host support across desktop platforms.

These are roadmap items unless the current source code and documentation explicitly identify them as implemented. See [ROADMAP.md](ROADMAP.md).

## Design principles

- **Local-first:** core control should work on a user's own machine and network.
- **Self-hosted:** users should retain control of the host service and their data.
- **Secure by design:** remote actions must be authenticated, authorized, validated, and restricted.
- **Device agnostic:** the control interface should work in modern browsers.
- **Extensible:** integrations should use documented interfaces and explicit permissions.
- **Transparent:** supported features and limitations should be documented honestly.

## Getting started

Installation and development instructions will be added after the current application source, runtime, and supported platforms have been audited. Do not expose an experimental host-control service directly to the public internet.

## Project documentation

- [Roadmap](ROADMAP.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Changelog](CHANGELOG.md)
- [Agent instructions](AGENTS.md)

## Contributing

Bug reports, feature proposals, documentation improvements, and code contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue before starting substantial work.

## Security

Because OpenDeck is intended to control a host computer, security is a core requirement. Please report vulnerabilities privately as described in [SECURITY.md](SECURITY.md). Do not publish exploit details in public issues.

## License

OpenDeck is licensed under the MIT License. See [LICENSE](LICENSE).

---

**OpenDeck — Your Devices. Your Controls. Your Deck.**
