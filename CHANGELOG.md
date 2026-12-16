# Changelog

All notable user-visible changes to Intelli-Repo are documented here. Versions follow Semantic Versioning with a beta-first progression.

## Unreleased

## v0.1.0-beta.2.12: 2026-12-16

Create a default Git ignore file during install and update

Date: 2026-12-16. Channel: beta. Profile: fix.

### Highlights

- Create a root .gitignore when it is missing, including when update selects the installed version.
- Ignore the local .intelli-repo/ directory and dotenv file while continuing to stage the exact agent submodule pins.
- Preserve existing ignore files and keep the dotenv configuration fallback for repositories that lack an explicit dotenv rule.

### Migration

Run make intelli-repo-update to review the proposed update. If the repository has no root .gitignore, the proposal includes the default rules. Review and commit the new file if you want to share it with other contributors.

### Rollback

Use intelli-repo update --rollback OPERATION_ID while the receipt is valid and the captured post-update state still matches. The .gitignore created by a successful update remains user-owned.

### Known limitations

The beta compatibility contract may change. Dotenv support is Linux-only and stores user-managed plaintext. Native macOS and Windows dotenv validation remains deferred. Installed lint and release capabilities remain planned. Agent skills require agent-mediated invocation.

### Verification

Install, update, rollback, and dotenv workflow tests cover default file creation, existing file preservation, same-version updates, dry runs, failure recovery, and staged agent pins.

## v0.1.0-beta.2.11: 2026-12-16

Keep Intelli-Repo updates compatible as release manifests grow

Date: 2026-12-16. Channel: beta. Profile: fix.

### Highlights

- Allow additional well-formed release asset checksums while verifying the command and provenance against the selected immutable tag.
- Recognize supported legacy installations by their exact published command digests and use the normal transactional upgrade path.
- Exercise the beta 2.2 checksum failure and pinned-installer recovery before publication.

### Migration

Use make intelli-repo-update on beta 2.10. If an older updater rejects a checksum entry, run the pinned v0.1.0-beta.2.11 installer with the same repository path and review the proposed update before approval.

### Rollback

Use intelli-repo update --rollback OPERATION_ID while the receipt is valid and the captured post-update state still matches.

### Known limitations

The beta compatibility contract may change. Dotenv support is Linux-only and stores user-managed plaintext. Native macOS and Windows dotenv validation remains deferred. Installed lint and release capabilities remain planned. Agent skills require agent-mediated invocation.

### Verification

Release checks cover fresh installation, checksum validation, exact legacy command recognition, pinned bootstrap migration, and preservation of existing inbox content.

## v0.1.0-beta.2.10: 2026-12-16

Migrate repository knowledge and default updates to the latest release

Date: 2026-12-16. Channel: beta. Profile: feature.

### Highlights

- Move the repository knowledge tree to knowledge/ and provide nine standard registers, including when empty.
- Migrate existing wiki/ trees and rename legacy standard registers while preserving user content and repository-specific directories.
- Run make intelli-repo-update to select the latest approved release and preview the change before approval. Use --version VERSION to select a specific release.

### Migration

From an installation that requires an explicit version, run .intelli-repo/bin/intelli-repo update --version v0.1.0-beta.2.10 from the repository root. Review the proposed path moves before approval. Resolve colliding layouts before retrying.

### Rollback

Use intelli-repo update --rollback OPERATION_ID to restore the captured layout and exact pins while the receipt is valid and the migrated tree still matches.

### Known limitations

The beta compatibility contract may change. Dotenv support is Linux-only and stores user-managed plaintext. Native macOS and Windows dotenv validation remains deferred. Installed lint and release capabilities remain planned. Agent skills require agent-mediated invocation.

### Verification

Checks cover fresh installation, legacy layout migration, prefix and root collision refusal, user content preservation, default update selection, exact version updates, and named rollback.

## v0.1.0-beta.2.9: 2026-10-07

Validate ordinary release scope and publication capability

Date: 2026-10-07. Channel: beta. Profile: fix.

### Highlights

- Derive release change scope from Git ancestry and exact shipped bytes.
- Verify publication capability and exact read-back without a version-scoped override.
- Preserve immutable tags, Parent pins, and no-op retry identity across publication.

### Migration

No runtime migration is required. Use the current stable or immutable bootstrap for an existing compatible installation.

### Rollback

Use intelli-repo update --rollback OPERATION_ID while its receipt remains valid and owned state is unchanged.

### Known limitations

The beta compatibility contract may change. Dotenv support is Linux-only and stores user-managed plaintext. Native macOS and Windows dotenv validation remains deferred. Installed lint and release capabilities remain planned. Agent skills require agent-mediated invocation.

### Verification

Release gates verify deterministic bytes, checksums, fresh installation, capability catalog agreement, user-file preservation, source exclusion, immutable Git identity, and Presentation read-back.

## v0.1.0-beta.2.8: 2026-10-07

Keep release documentation aligned with the shipped capability catalog

Date: 2026-10-07. Channel: beta. Profile: documentation.

### Highlights

- Generate the public release summary, changelog section, and versioned note from one version-specific manifest.
- Document every shipped agent skill, alias, invocation mode, and availability state using the executable capability catalog.
- Verify exact documentation bytes before publication and during immutable release retries.

### Migration

No runtime migration is required. Use the current stable or immutable bootstrap for an existing compatible installation.

### Rollback

Use intelli-repo update --rollback OPERATION_ID while its receipt remains valid and owned state is unchanged.

### Known limitations

The beta compatibility contract may change. Dotenv support is Linux-only and stores user-managed plaintext. Native macOS and Windows dotenv validation remains deferred. Installed lint and release capabilities remain planned. Agent skills require agent-mediated invocation.

### Verification

Release gates verify deterministic bytes, checksums, fresh installation, capability catalog agreement, user-file preservation, source exclusion, immutable Git identity, and Presentation read-back.

## v0.1.0-beta.2.6: 2026-10-07

### Highlights

- Added a deterministic, harness-neutral capability catalog with text and JSON output.
- Added capability inspection and exact instruction retrieval for installed agent-mediated skills.
- Added truthful disabled, unavailable, alias, and invalid-package dispositions without named-harness dependencies.
- Published the capability-discovery implementation in the public beta distribution.

## v0.1.0-beta.2.1 — 2026-08-26

### Highlights

- The stable and immutable bootstraps now accept and verify the generated banner and versioned release-note checksum entries instead of rejecting their own release manifest.

## v0.1.0-beta.2 — 2026-08-26

### Highlights

- Base, wiki, and operator agents now ship their required executable capability baselines.
- The public README and banner are generated from the committed design source.
- New installations create every standard wiki register and preserve user-owned content.
- Compatible beta.1 updates backfill missing scaffold paths and preserve later user additions during rollback.
- Release notes, checksums, and provenance can be projected into a separately approved GitHub prerelease without allowing the hosting interface to mutate Git refs.
- Linux users can explicitly select a repository-local .intelli-repo/.env provider, retrieve one named value through a bounded consumer, and check readiness without exposing the value. Windows and macOS support remain unavailable pending future validation.

## v0.1.0-beta.1 — 2026-08-20

First public beta of the exact-pinned Intelli-Repo agent substrate and repository-local lifecycle tooling.

### Added

- Authoritative sources for the stable bootstrap, lifecycle command facade, public documentation, licensing, security posture, and sanitized provenance.
- POSIX-shell and capability-based runtime preflight without host-permutation certification.
- Read-only structured doctor results, optional approved agent configuration, exact-version lifecycle updates, lifecycle-protocol compatibility checks, and named-receipt rollback with intervening-state refusal.
- Exact-version installation, ownership-checked conservative uninstall, separately confirmed bounded purge, failure recovery, and clean reinstall.
- Executable POSIX-capability, adversarial-input, redaction, lifecycle, reproducibility, and release-refusal conformance gates with exact revision evidence.

### Security

- Apache-2.0 "AS IS" distribution with no guaranteed support, response time, security maintenance, fixes, or confidential vulnerability-reporting channel.
- Inspectable immutable tagged scripts, exact component provenance, and checksums for user-directed risk evaluation.

### Migrations

- No migration is required because this is the first public release. Later compatible updates record their migration disposition before mutation.

### Rollback and removal

- A successful compatible update can be reversed with `intelli-repo update --rollback OPERATION_ID` while its receipt remains valid and owned state has not changed.
- Ordinary uninstall removes only exact Intelli-Repo-owned integration and preserves user configuration, knowledge, workspace content, unrelated files, unrelated submodules, and Git history.

### Known limitations

- This beta defines a pre-1.0 compatibility contract that may change in a later release.
- Host compatibility is determined by the declared POSIX shell-and-capability contract; the project does not certify operating-system, distribution, WSL, architecture, container, or CI permutations.
- GNU Make integration is optional. Direct repository-local command execution remains the canonical interface.
- Agent-provided `lint`, `audit`, `ingest`, `task`, and `release` capabilities fail closed until their respective implementations are present.
