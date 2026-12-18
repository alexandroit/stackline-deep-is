# Changelog

## 1.0.7 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196, CVE-2026-144291), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 8).

## 1.0.6 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.5 - 2026-11-04

- Update development dependency overrides for current security fixes.
- Use patched Node.js tooling and validate release metadata against the package manifest.

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## [1.0.1] - 2026-08-26

### Added

- Public interactive comparator and machine-readable documentation.
- Pinned CI, CodeQL, and immutable npm publication workflows.
- Documentation build, crawler metadata, package checks, and production audit
  gates.

### Changed

- Public repository metadata to the canonical `stackline-deep-is` repository.

## [1.0.0] - 2026-08-26

### Added

- Cycle-safe and stack-safe iterative object-graph traversal.
- Native ESM and browser distribution entry points.
- TypeScript declarations compatible with legacy CommonJS consumers.
- Differential tests against the complete `deep-is@0.1.4` behavior baseline.
- Deep-graph, cyclic-graph, package, browser, and optionator smoke tests.
- Security, migration, compatibility, provenance, and maintenance documents.

### Changed

- Package name to `@stackline/deep-is` for independent maintenance.
- Development and release verification to current tooling.

### Preserved

- The callable CommonJS API and legacy equality semantics.
- Zero runtime dependencies.
- The original MIT license and copyright notices.

[Unreleased]: https://github.com/alexandroit/stackline-deep-is/compare/v1.0.2...HEAD
[1.0.1]: https://github.com/alexandroit/stackline-deep-is/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/alexandroit/stackline-deep-is/tree/v1.0.0
