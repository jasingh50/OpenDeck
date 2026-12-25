# OpenDeck Roadmap

This roadmap describes intended work, not a promise that a feature is already implemented. Priorities may change based on testing and community feedback.

## Phase 0 — Establish the foundation

- [ ] Confirm the current application source, framework, and runtime.
- [ ] Document the existing architecture and supported platforms.
- [ ] Make a reproducible local development setup.
- [ ] Add automated formatting, linting, type-checking, and tests appropriate to the actual stack.
- [ ] Define the host/client communication protocol.
- [ ] Publish security and contribution guidance.

## Phase 1 — Reliable local control

- [ ] Host service starts reliably and reports health.
- [ ] Browser client connects to the host on the local network.
- [ ] Device pairing, authentication, and revocation.
- [ ] Customizable button grid and basic layout persistence.
- [ ] System volume and mute controls.
- [ ] Media playback controls and now-playing metadata.
- [ ] Application launching through explicit, configured actions.

## Phase 2 — Personalization and workflows

- [ ] Multiple pages and profiles.
- [ ] Custom icons, labels, colors, and images.
- [ ] Keyboard shortcuts and multi-step macros.
- [ ] System monitoring widgets.
- [ ] Multiple paired devices and per-device layouts.

## Phase 3 — Extensibility

- [ ] Documented plugin API and permission model.
- [ ] Plugin lifecycle, validation, and error handling.
- [ ] Initial integrations selected with community input.
- [ ] Plugin examples and developer documentation.

## Phase 4 — Platform support and stable release

- [ ] Validate Windows support and publish installation guidance.
- [ ] Evaluate macOS and Linux host adapters.
- [ ] Accessibility, performance, and reliability testing.
- [ ] Threat model and security review.
- [ ] Versioned releases, upgrade guidance, and support policy.

## Principles

1. Local-first by default; cloud services must be optional.
2. Security is a product requirement, not a later enhancement.
3. A feature is not complete until it is tested and documented.
4. Prefer platform adapters behind stable interfaces over platform checks throughout the application.
5. Keep the first stable release focused and dependable.
