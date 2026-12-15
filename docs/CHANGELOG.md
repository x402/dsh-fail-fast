# Changelog

All notable changes to this package are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this package adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-16

### Added

- DSH 0.3 support: verified live on DSH 0.3.0-rc.2. A single batch with a failing
  `read` followed by a `write` skipped the write with `FailFastSkippedError` /
  `SKIPPED_AFTER_FAILURE` and left no file behind. `engines.dsh` is now
  `^0.2.0-rc.2 || ^0.3.0-rc.2`, covering the 0.2 and 0.3 lines while excluding 0.4
  prereleases.
- Repository icon shown at the top of both READMEs: `docs/assets/icon.svg`, the
  existing vector source. The 180×180 raster export `docs/assets/icon-180.png` is
  kept for the plugin-list storefront tile, whose `icon:` field only accepts
  GitHub-hosted raster images.

## [0.3.1] - 2026-11-01

### Changed

- Plugin Manager title: the Chinese title is now `工具批次失败即停` (was
  `工具批次快速失败`), and both locale descriptions now name the `fail-fast`
  policy explicitly. The English title, `Fail-Fast Tool Batches`, is unchanged.
- README (both languages): rewrote the intro so each paragraph has one job — plugin
  behavior, DSH's existing scheduling plus the failure-handling gap, then the
  dependency-order insight and recovery loop. Removed repeated scheduling
  descriptions, replaced literal translations (`emit`, `expired`), unified quotation
  marks, and named the `fail-fast` mechanism in the first sentence. The npm
  description now uses the same "remaining unstarted call" wording.

## [0.3.0] - 2026-10-27

### Added

- Tag-driven release workflow (`.github/workflows/release.yml`): pushing
  `v<version>` re-runs the release checks, publishes to npm with provenance via
  npm's OIDC trusted publishing (no stored `NPM_TOKEN`) and creates the GitHub
  Release from the changelog entry. `workflow_dispatch` re-runs a release for an
  existing tag.
- `scripts/check-release.mjs`, one release guard shared by the workflow and
  `prepublishOnly`: the tag must equal `v<package.json version>`, the CHANGELOG
  must have a section for the version, the version must not be published yet,
  and the syntax check plus offline tests must pass.

### Changed

- Release process is now tag-driven: bump `version` and CHANGELOG, push `main`,
  then push the `v<version>` tag; CI publishes. A manual `pnpm publish` remains
  an emergency fallback and runs the same guard.

## [0.2.0] - 2026-10-26

### Added

- Published to the npm registry as `dsh-fail-fast`, so the bundle installs by
  package name and the plugin manager reports and installs newer versions.
  GitHub repository URLs and local checkouts remain supported as alternative
  install sources.
- Declared the DSH compatibility range in `package.json`
  (`engines.dsh`: `>=0.2.0-rc.2 <0.3.0`).

### Changed

- Group-aware fail-fast: dropped the `agent-loop.maxParallelToolCalls: 1`
  override. DSH already runs one ordering group at a time, so the plugin now
  keeps the configured parallelism inside a group and only denies calls that
  have not started once a failure has committed. Parallel reads stay parallel.
- Skip notice now says "every call that had not started yet in the batch"
  instead of "every later call", matching the group semantics.
- README (both languages) now documents only the plugin's features, behavior and
  install steps; development notes (verification log, version/interface tracking,
  repository layout, background research) were removed.

### Removed

- The `agent-loop` config override from `cordis.patch.yml`; the bundle patch now
  only inserts the plugin row.

## [0.1.0] - 2026-10-26

### Added

- Initial `dsh-fail-fast` bundle: tracks one model step's tool calls, remembers
  the first failed call, and denies the calls after it with a synthesized
  `FailFastSkippedError` / `SKIPPED_AFTER_FAILURE` result.
- Offline smoke tests over a mock Cordis context.
