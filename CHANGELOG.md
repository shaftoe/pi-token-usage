# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.5] - 2026-12-11

### Fixed

- split JSONL records on LF only (#89)

## [0.4.4] - 2026-12-05

### Changed

- **deps**: bump dependencies, Pi to v1.8.0
- **deps-ci**: update dependency @alexanderfortin/semantic-release-keep-a-changelog to ^0.6.4 (#73)
- **deps-dev**: update dependency eslint to ^10.16.0 (#86)
- **deps-dev**: update pnpm to v12.23.0 (#78)

## [0.4.3] - 2026-11-28

### Changed

- **deps**: bump dependencies

## [0.4.2] - 2026-11-28

### Changed

- **deps**: bump deps, Pi to v1.7.0

## [0.4.1] - 2026-11-17

### Changed

- **deps**: bump all deps, Pi to v1.5.2
- **deps-ci**: bump cycjimmy/semantic-release-action from 6 to 8 (#77)
- **deps**: bump deps, Pi to v1.3.0
- **deps-dev**: update dependency @alexanderfortin/semantic-release-keep-a-changelog to ^0.5.0 (#64)
- **deps-dev**: update dependency eslint to ^10.12.0 (#67)
- **deps-dev**: update npm dev dependencies (#62)
- **deps-dev**: update pnpm to v12.11.2 (#69)
- **deps-dev**: update pnpm to v12.14.0 (#76)
- **deps-dev**: update vitest monorepo to ^5.0.3 (#63)

## [0.1.1] - 2026-04-07

### Fixed

- code quality cleanups and improvements

## [0.1.0] - 2026-04-07

### Added

- Initial release with `/token-report` command for Pi coding agent
- Table, CSV, JSON, and Markdown output formats
- TUI overlay for interactive table view
- Session file scanning and parsing from `~/.pi/agent/sessions`
- Token usage and cost aggregation by model+provider
- CI workflow for automated testing, coverage, and NPM publishing

[unreleased]: https://github.com/shaftoe/pi-token-usage/compare/v0.4.5...HEAD
[0.4.5]: https://github.com/shaftoe/pi-token-usage/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/shaftoe/pi-token-usage/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/shaftoe/pi-token-usage/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/shaftoe/pi-token-usage/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/shaftoe/pi-token-usage/compare/v0.4.0...v0.4.1
[0.1.1]: https://github.com/shaftoe/pi-token-usage/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/shaftoe/pi-token-usage/releases/tag/v0.1.0
