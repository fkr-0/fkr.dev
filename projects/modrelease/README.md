# modrelease

`modrelease` is a Rust framework for keyboard-driven popup menus centered around the
idea of exploring the ergonomic benefits (in certain situations) of using
modifier-including key-combinations in a sense that they do not simply execute a desired
function, but effectively operating two staged, as the confirmation of an operation
choice would only happen on modifier release, allowing users to correct there operation
midway. Most famous is this concept probably from MS operating systems `Alt+Tab`
behaviour, that previews the selection of a opened window, but only actually drops you
into it if you release `Alt` key, allowing you to choose another window by iteratively
pressing `Tab` or even abort process through `Esc`.

## What It Provides

- Core event/update pipeline for menu workflows.
- Reusable UI widgets for list and tab-oriented menus.
- Workflow keymaps with action metadata:
  - master defaults: `Esc` (`cancel`), `Mod+.` (`show_help`)
  - state-local keymaps for multi-stage flows.
- Utility modules for workspace and window-oriented workflows.
- Examples that exercise framework behavior (`filter_tab_menu`, `workspace_menu`, others).

## Example-Menus!!!
- filter_tab_menu :: switching my windows for over a year now
- workspace_menu :: probably i3 only experimental
- Rainbows
- GoL
- Clock
- Weather
- Systray-Menu as a real example of usage as lib

## Current Architecture Direction

- Keep framework logic in `modrelease` crate (`src/core`, `src/ui`, `src/util`).
- Move app-domain workflows that are not generally reusable into their own crates.
- Use `WorkflowKeymaps` + `ActionSpec` as the common key/action protocol.

## Systray Integration

- Systray menu work is now structured as a separate crate:
  - `systray-menu/README.md`
- It depends on `modrelease` for generic keymap primitives while keeping systray data and dispatch concerns decoupled.

## Build And Test

```bash
cargo test
cargo check --example filter_tab_menu
cargo check --example workspace_menu
cd systray-menu && cargo test
```
