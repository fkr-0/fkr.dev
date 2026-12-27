# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Changed
- Reworked `TODO.md` into an overhaul-readiness backlog with concrete completion criteria and removed stale/duplicated checklist items.

## [0.5.0] - 2026-08-30

### Added
- Context-help and workspace-menu behavior that keeps transient menu focus explicit and makes action selection predictable across modifier-release workflows.
- Broader browser/editor window matching for the filter-tab example, including Chromium-family, Firefox, Nyxt, Emacs, and terminal-editor identities.

### Changed
- The filter-tab example now hides the tab bar by default and sizes popups from the visible menu content instead of reserving dead tab-bar space.
- Window selection focuses the chosen X11 window immediately and recenters the transient menu without the previous deferred focus scheduler.
- Default application and UI model dimensions are reduced to compact menu-oriented bounds.
- Debug and test Cargo profiles disable incremental compilation to prevent large local compiler caches from accumulating.

### Fixed
- Modifier-release confirmation more reliably resolves the active or focused visible menu before executing the selected action.
- Hidden tab bars now collapse their layout geometry to zero so they cannot distort popup sizing.

## [0.4.0] - 2026-02-27

### Added
- Small `clap` CLI interfaces for:
  - `examples/filter_tab_menu.rs` (`--tab`, `--activation`, `--log-file`, `--no-kill-existing`)
  - `examples/workspace_menu.rs` (`--activation`, `--workspace-key`, `--window-key`, `--kill-workspace`)
- Shared example CLI parsing module in `src/util/example_cli.rs`.
- Regression coverage for modifier-release behavior across default example profiles:
  - `M-d` (`window_list_menu_example`)
  - `M-t` (`tab_menu`)
  - `S-u` (`filter_tab_menu`)
- CLI parsing test coverage in `tests/example_cli_tests.rs`.

### Changed
- `systray-menu/README.md` now includes usage commands and companion example CLI help/run commands.
- Updated legacy update tests in `tests/update_tests.rs` to align with current command-driven update semantics.

### Fixed
- Doctest issues in `src/core/ewmh.rs` and `src/ui/animation.rs` so full `cargo test` passes (including doc tests).

## [0.3.0] - 2026-02-27

### Added
- Framework-level workflow keymap model with action metadata (`id`, `short_doc`, optional `long_doc`, operation) and state-aware resolution.
- Default master key bindings for workflow apps:
  - `Esc` -> `cancel`
  - `Mod+.` -> `show_help`
- Workspace flow behavior for stage-local cancel and workspace-level destructive action:
  - cancel window selection without closing full workspace menu
  - workspace action to kill all windows and refresh list
- `filter_tab_menu` action support for toggling floating/tiled state (`Space`).
- New standalone crate: `systray-menu/` (depends on `modrelease`) with:
  - systray snapshot model
  - payload parser
  - workflow keymaps
  - signal dispatch namespacing
  - host action-spec adapter (`ActionSpec`) and integration smoke example
- New and expanded test coverage:
  - workflow keymaps
  - workspace keymap/input flow/snapshot/preview behaviors
  - workspace preview render-model tests for layout badge and icon fallback behavior
  - systray parser/keymap/dispatch/host integration tests

### Changed
- Workspace and systray plan tasks were completed and the corresponding plan files removed.
- `README.md` now documents architecture boundaries and testing entry points.

### Fixed
- EWMH atom type ambiguity in `src/core/ewmh.rs` via explicit atom conversion.
- Minor update pipeline warning cleanup in `src/core/update.rs`.
