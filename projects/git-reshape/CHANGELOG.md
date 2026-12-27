# Changelog

All notable changes to git-reshape are documented here. The project follows
[Semantic Versioning](https://semver.org/) and uses an Unreleased section for
work that has not yet been tagged.

## [Unreleased]

### Changed

- TUI control/help labels now include commit preview and distinguish clearing
  marks from other selection state.
- Tag operation failures now retain the original tag ref when possible and
  report whether recovery is required or the operation was blocked safely.

### Fixed

- Staged submodule-pointer changes are preserved across history rewrites even
  though native `git stash` does not save gitlink-only changes.
- Annotated tags that directly target tree or blob objects keep those targets
  when tagger metadata is rewritten; non-commit move targets remain rejected.
- Annotated tags with an empty message can still have their tagger metadata
  edited from the TUI.

## [0.6.0] - 2026-07-19

### Added

- Transactional autostash support for rebase-based history operations. Staged,
  unstaged, and untracked files are restored with their index state intact.
- `--dirty-worktree=autostash|refuse` for both command-line entry points.
- `--version` for both command-line entry points.
- Optional rotating file logging through `--log-file`, `--log-level`,
  `GIT_RESHAPE_LOG_FILE`, and `GIT_RESHAPE_LOG_LEVEL`.
- Conflict recovery bundles under `.git-reshape-recovery/<timestamp>/`, with a
  retained stash, recovery instructions, and a binary-capable patch snapshot.
- Automatic old-to-new commit mapping through Git's `post-rewrite` hook so
  affected tags can be moved to rewritten commits or deleted as requested.

### Changed

- Automatic restoration now uses `git stash apply --index` followed by an
  explicit drop instead of `stash pop`, so the saved copy is not destroyed
  before a successful restore.
- Dirty submodule internals no longer block top-level history rewriting; changed
  submodule pointers are still treated as real superproject changes.
- Git metadata backups are grouped under `.git-backups/<timestamp>`.
- Development dependency ranges now have explicit major-version ceilings.
- Ignore rules cover local environments, caches, coverage output, backups, and
  recovery artifacts.
- Package version metadata now has one source of truth in
  `git_reshape.__version__` through Hatch's dynamic-version support.
- Existing executable `post-rewrite` hooks are chained while rewrite mappings
  are captured.

### Fixed

- The recurring “Working tree is not clean; commit, stash, or discard changes”
  failure in repositories whose only reported dirt came from submodule contents.
- Existing stashes are no longer at risk: only the exact stash object created by
  git-reshape is dropped after restoration.
- Local changes are restored even when the requested history operation itself
  fails.
- The TUI's “Move Tags” action now performs the requested relocation instead of
  merely refreshing the commit list.
- Annotated-tag moves preserve complete multiline messages, and tag replacement
  no longer deletes the original ref before creating its successor.
- Multi-tag updates roll every affected ref back if one update fails.
- Several strict-lint and strict-mypy issues in the TUI and tests.

## [0.5.0] - 2026-05-21

### Added

- Annotated-tag discovery and metadata editing.
- Tag-aware rewrite confirmation screens and tag selection UI.
- Tag move and deletion primitives with regression tests.

## [0.4.0] - 2026-04-02

### Added

- Commit rewording, identity/date rewriting, squashing, rewind, semantic commit
  helpers, Textual UI, and automatic Git metadata backups.
