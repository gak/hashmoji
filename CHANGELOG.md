# Changelog

All notable changes to hashmoji will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-11-28

This release changes the emoji set, so most values now give a different emoji than in 0.1.x.

### Added

- Support for Unicode 17.0 emoji, and a `v1700` feature.

### Changed

- When more than one version feature is enabled, the lowest one is used. Before, the build
  panicked. Cargo can enable two version features when two crates in one build each pick one.
- Updated `twox-hash` to 2.x. The hash output is the same.
- The minimum supported Rust version is now 1.81, because `twox-hash` 2.x needs it.

## [0.1.3] - 2026-11-28

### Fixed

- `variable()` no longer panics on an empty range. It returns `range.start` emojis.
- The generator no longer writes a `derive` feature for the removed derive crate.
- Docs: the function list, the supported version list and the README Unicode version were wrong.

### Added

- Docs: a Stability section that says what can change the emoji for a value.
- CI workflow that runs `just test`.

## [0.1.2] - 2025-01-15

### Changed

- Readme for crates.io fix.

## [0.1.1] - 2025-01-15

This release changed the emoji set, so most values give a different emoji than in 0.1.0.
It should have been a minor release.

### Added

- Support for Unicode 16.0 emoji.

### Removed

- Removed unused/unimplemented derive crate.
