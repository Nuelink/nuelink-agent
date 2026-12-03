# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project follows Semantic Versioning.

## [Unreleased]

### Fixed

- Corrected the CLI 1.5.0 registry integrity in the source lockfile so clean installs match the registry artifact.
- Strengthened publish workflows with mandatory timezone confirmation, the 10-minute scheduling lead time, and post-mutation read-back guidance.
- Clarified Node.js requirements, secret-manager use, saved credential protection, portable Skill installation, and media processing delays.
- Aligned package and plugin metadata at version 1.1.1.

### Added

- Google Business Profile EVENT and OFFER post fields to the CLI publish workflow and request example.
- Documented the Public API `aiGenerated` post-creation field in CLI workflows and request examples.
- Initial repository setup for maintaining and reviewing skills.
- Governance docs: contributing guide and security policy.
- CI workflow for markdown linting and skill validation.
- Skill validator script to enforce frontmatter and structure requirements.
- Repository hygiene files: editor config, git attributes, gitignore, markdownlint config.
- Pull request template for consistent review quality.
- Repository license.
- This changelog.
- Postman-derived examples catalog under `examples/` and skill links to expected payloads/responses.
- Quick start guide (`QUICK_START.md`) for fast onboarding.
- Repository map (`PROJECT_STRUCTURE.md`) describing folders and responsibilities.
- API endpoint reference (`API_ENDPOINTS.md`) aligned with current skills.
- Skill-local reference guides under `skills/<skill>/references/` for portable installation.
- Safety-first mutation workflow guidance across create/upload/publish skills.
- Trigger and boundary metadata in skill frontmatter for better routing.
- Native Codex and Claude Code plugin manifests with `.mcp.json` remote MCP configuration.
- Canonical 3-skill architecture: `nuelink-cli-setup`, `nuelink-cli-manage`, `nuelink-cli-publish`.
- Behavior fixture test harness at `tests/behavior/fixtures.json`.
- Behavior validation script at `scripts/validate-behavior.mjs`.
- Directory-ready Codex metadata with listing URLs, icon, and OpenAI review cases.
- MCP distribution runbook covering Registry, Claude, ChatGPT, Muse, and downstream catalogs.

### Changed

- Updated repository and skills documentation with native skill discovery locations and trust guidance.
- Updated quick-start guidance to prefer environment-variable auth in CI contexts.
- Converted legacy 9-skill modules into compatibility aliases to preserve existing integrations.
- Updated CI to run behavior validation in addition to structure and markdown checks.
- Aligned the Codex and Claude plugin manifests at version 1.1.0.
