# git-reshape

Inline Textual TUI for local Git history surgery.

Current features:

- upward repository discovery from the current working directory
- commit list with selection marker, date, short hash, subject, and pushed-to-origin flag
- default `.git-backups/<timestamp>` backup before destructive actions
- reword of any commit reachable from `HEAD`
- semantic / conventional header helper with breaking-change `!` support
- identity rewrite for one selected commit or arbitrary marked commits
- optional committer rewrite mode during identity rewrite
- date rewrite for one selected commit or arbitrary marked commits
- contiguous-range squash of marked commits into the oldest selected commit
- rewind from `HEAD` through the selected commit while keeping the working tree content unchanged
- inline modal editor or external `$EDITOR` for message editing
- non-contiguous multi-select for identity/date rewrite workflows
- tagger-metadata editing for annotated tags (`T` keybinding); tag messages stay unchanged in the TUI
- automatic relocation or deletion of tags affected by rewrite operations
- transactional autostash for staged, unstaged, and untracked top-level changes
- retained-stash recovery bundles when automatic restoration conflicts
- optional rotating debug logging without writing into the Textual terminal

## Run

```bash
uv sync
uv run git-reshape
```

Useful flags:

```bash
uv run git-reshape --editor-mode inline
uv run git-reshape --editor-mode external
uv run git-reshape --version
uv run git-reshape --no-inline
uv run git-reshape --no-backup
uv run git-reshape --dirty-worktree refuse
uv run git-reshape --log-file ~/.local/state/git-reshape/debug.log --log-level DEBUG
```

The default dirty-worktree policy is `autostash`. Use `refuse` to retain the old
strict clean-worktree behavior.

## Controls

- `r`: reword using configured mode
- `i`: reword inline
- `e`: reword with `$EDITOR`
- `t`: semantic / conventional subject helper
- `T`: edit annotated-tag tagger metadata
- `a`: rewrite author, optionally also committer
- `d`: rewrite author and/or committer dates
- `space`: toggle mark on the current commit row
- `x`: clear all marks
- `p`: toggle the selected commit-message preview
- `s`: squash the selected commit, or a marked contiguous range
- `w`: rewind from `HEAD` through the selected commit
- `Ctrl+R`: refresh
- `q`: quit

When a history rewrite affects tags, the confirmation flow offers **Move Tags**
and **Delete Tags**. Move preserves annotated-tag metadata and lightweight-tag
identity while relocating the tag to the rewritten commit.

## Selection semantics

- marking is non-contiguous
- identity and date rewrite operate on all marked commits
- squash requires the marked commits to be contiguous in history order

## Safety semantics

- rebase-based operations autostash top-level staged, unstaged, and untracked
  changes by default, perform the rewrite, then restore the exact stash with
  `git stash apply --index`
- the autostash is dropped only after restoration succeeds; unrelated existing
  stashes are never popped or dropped
- dirty files inside submodules are ignored because git-reshape does not rewrite
  submodule repositories; a changed submodule pointer still counts as a real
  top-level change and staged gitlink updates are preserved/restored separately
  from the normal file autostash
- rewind uses Git's native `reset --mixed` preservation instead of autostash,
  because exposing discarded commits as worktree changes is the purpose of that
  operation
- unmerged paths are always rejected
- affected tags are updated inside the same rewrite worker using Git's
  `post-rewrite` old-to-new commit map; existing executable `post-rewrite` hooks
  are chained rather than bypassed
- annotated tag moves preserve the complete multiline message and metadata; if
  one tag update fails, all affected tag refs are restored to their original
  object IDs
- backups are created by default under `.git-backups/<timestamp>`
- the backup path is added to `.git/info/exclude` so it does not pollute status output
- if `stash apply --index` conflicts, the stash is retained and recovery material
  is written to `.git-reshape-recovery/<timestamp>/`

To disable automatic preservation and require a clean worktree:

```bash
uv run git-reshape --dirty-worktree refuse
```

## Logging

Logging is quiet by default so the Textual UI remains intact. Enable a rotating
file log explicitly:

```bash
uv run git-reshape \
  --log-file ~/.local/state/git-reshape/git-reshape.log \
  --log-level DEBUG
```

Equivalent environment variables are `GIT_RESHAPE_LOG_FILE` and
`GIT_RESHAPE_LOG_LEVEL`. Git commands, return codes, and durations are logged;
environment values are not written to the log.

## Development

```bash
uv sync --group dev
uv run ruff check src tests
uv run mypy src
uv run pytest
uv build
```
