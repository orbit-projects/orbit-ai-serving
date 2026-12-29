# Changelog

All notable changes to `orbit-ai-serving` are documented here.

## [0.1.0a1] - Unreleased

### Changed

- Remove workspace-specific development commands and current registry-status wording.
- Clarified that no serving behavior is implemented and removed unused runtime dependencies and the
  matching CI checkout.

- Point package metadata source, issue, and documentation links to the Orbit Projects repository.

### Added

- Added pre-alpha serving development and release guidance for bounded operations, health claims,
  and adapter compatibility.
- Clarified workspace installation and current PyPI status.
- Established the initial repository boundary and development policy.
- Use the upstream Orbit AI repository in CI, skip editable workspace dependencies during audit,
  and upgrade setuptools before the Python 3.11 audit.
