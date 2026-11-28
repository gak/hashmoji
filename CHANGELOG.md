# Changelog

All notable changes to hashmoji will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

### Added

- Support for Unicode 16.0 emoji.

### Removed

- Removed unused/unimplemented derive crate.
