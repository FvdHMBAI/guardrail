# Changelog

## [0.5.0] - unreleased

### Changed
- postinstall shows the three-step path (init, pentest, upgrade --trial) instead of a single line. Trial wording is accurate: free for 14 days via Stripe, card required.

### Fixed
- `guardrail --version` reported 0.4.8 in the 0.4.9 package; version string now matches package.json.

### Included since 0.4.6
- 0.4.7 to 0.4.9: Pro trial via Stripe with email (0.4.8), `public_publish_guard` as 14th core guard (0.4.9), contributor path and Windows/WSL2 docs, actionable messages in `mass_update_guard`.
