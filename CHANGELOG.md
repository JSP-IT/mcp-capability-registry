# Changelog

## Unreleased

### Changed

- CI audits the dependencies with `npm audit` and fails on known vulnerabilities of moderate or higher severity
- Dependabot keeps the npm dependencies (weekly) and GitHub Actions (monthly) up to date
- Updated the development-only transitive dependencies `cross-spawn` (7.1.2) and `minimatch` (11.0.12) to fix known vulnerabilities
- Updated the development dependencies `eslint` and `@eslint/js` to 10 together; read errors now keep the original error as their `cause`
- Dependabot updates `eslint` and `@eslint/js` as one group and leaves major versions of `@types/node` alone, because the types follow the oldest supported Node.js

## v0.1.0

Initial public release.

### Added

- Offline JSON snapshots for MCP tools, resources, resource templates, prompts, server identity (`serverInfo`), server capabilities, and instructions
- Deterministic, locale-independent normalization and sorting
- Added, removed, and modified change detection with a summary count
- Separate `metadataChanges` for protocol version, server identity, server capabilities, and instructions
- Conservative breaking-change classification for removals and newly required tool or prompt arguments
- Recursive redaction of credential-like values (JSON Schema property names are preserved)
- Reporting of unknown fields, malformed entries, duplicate identifiers, paginated input, and unrecognized protocol versions
- Recognition of MCP protocol versions `2024-11-05`, `2025-03-26`, `2025-06-18`, `2025-11-25`, and `2026-07-28`
- `compare` accepts both raw MCP JSON and previously written snapshots
- CLI `snapshot`, `compare`, and `demo` commands with `--help`, `--version`, and distinct exit codes
- Synthetic before/after examples
- Type-check, build, test, lint, and Node.js 22/24/26 CI
