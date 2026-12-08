# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

### Changed

- Cover: the official logo of Aqara (with its trademark notice)

## [Unreleased]

## [0.1.3] - 2026-12-08

## [0.1.2] - 2026-12-02

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-19

### Added

- First version: the devices of an Aqara account through the official Aqara
  Open API (the user's developer project, regional server, account authorized
  by a verification code asked on a click only, tokens renewed and saved in
  Gladys): sensors, detectors, plugs, lights and curtain positions (read
  only) from the trait model; turning off never held, confirmed by follow-up
  reads; locks, cameras, valves, garage doors, heating and cooking read only; daily
  call budget, 429/5xx pauses, refusals kept in `/data` without any secret.

[Unreleased]: https://github.com/LM1LC3N7/gladys-aqara/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-aqara/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-aqara/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-aqara/releases/tag/v0.1.1
