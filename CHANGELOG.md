# Changelog

All notable changes to Rust-a-Log are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project uses semantic versioning.

## [0.2.0] - 2026-12-03

### Added

- The compact TUI rows show every structured field, including nested objects,
  instead of dropping fields after the first row.
- A verified Windows firewall guide for direct LAN viewing with a specific
  receiver, viewer address and executable.
- A tag-triggered release workflow that creates the GitHub release, attaches
  the native archives and checksums, and publishes the crate when crates.io
  Trusted Publishing is configured.

### Changed

- The README documents the 0.2.0 display fixes and no longer describes them as
  source-only changes.
- The release archives include `CHANGELOG.md`.

## [0.1.1] - 2026-10-12

- LAN connections with token authentication and remote TUI viewers.
- Python and Ruby adapters.
- Direct Windows-to-Mac TUI viewing.

## [0.1.0] - 2026-10-12

- Local receiver, TUI, process capture and the first four language adapters.
