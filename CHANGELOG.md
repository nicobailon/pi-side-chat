# Changelog

## [Unreleased]

### Fixed

- Opening side chat during the main session's first request no longer drops the only user message, which made Anthropic and Claude Code bridge models reject every side-chat turn.
- The mouse wheel over the side chat scrolls its transcript instead of the main view underneath.

## [0.4.0] - 2026-09-28

### Highlights

- Use side chat in Oh My Pi while keeping the same workflow on Pi.
- Chat with extension-provided models, including Claude bridge models, without provider errors.
- Keep side-chat provider sessions separate from the main conversation.
- Turn reasoning off reliably when using OMP.

### Added

- Oh My Pi (OMP) support for focus switching, the input editor, and API-key lookup, with Pi behavior unchanged. Thanks to [@devgony](https://github.com/devgony) for PR #13, tested with OMP 18.1.11.

### Changed

- Side chat now requires Pi 0.86.0 or newer.

### Fixed

- Extension-provided models, such as Claude bridge models, now work in side chat without a "No API provider registered" error.
- Side-chat requests now use a separate session ID from the main conversation and keep it across turns and tool calls.
- Thinking level `off` now disables reasoning correctly on OMP instead of sending `"off"` as an effort level (PR #13).

## [0.3.0] - 2026-09-04

### Highlights

- Keep custom shortcuts when updating or reinstalling the extension.
- Store shortcut settings alongside your other Pi settings.
- Toggle fullscreen without conflicting with pi-interactive-shell.

### Added

- Load custom shortcuts from `pi-side-chat.json` in the Pi agent directory (`~/.pi/agent` by default, or `$PI_CODING_AGENT_DIR` when set). Thanks to [@Jish2](https://github.com/Jish2) for PR #11.

### Changed

- Changed the default fullscreen shortcut from `Alt+Shift+F` to `Alt+Shift+M` to avoid conflicting with pi-interactive-shell's focus shortcut.
- The module-local `config.json` is no longer read. Move custom settings to `pi-side-chat.json` in your Pi agent directory. Default shortcuts need no configuration.

## [0.2.0] - 2026-08-23

### Highlights

- Open side chat in fullscreen when you need more room.
- Switch between read-only and edit mode reliably on current pi versions.
- Ask side questions while the main agent is busy without the side chat taking over the main task.

### Added

- Added configurable fullscreen toggling for the side-chat overlay. Thanks to [@johnrichardrinehart](https://github.com/johnrichardrinehart) for PR #3.

### Fixed

- Fixed Ctrl+T edit-mode toggling on current pi versions. Thanks to [@johnrichardrinehart](https://github.com/johnrichardrinehart) for PR #2.
- Fixed side chats opened during main-agent tool calls so copied main context is treated as background context, not as the side chat's own task. Thanks to [@yceachan](https://github.com/yceachan) for issue #5 and the PR #8 design.

## [0.1.4] - 2026-04-15

- Fixed npm packaging so pi installs the extension source files correctly
- Added pi package manifest metadata and corrected preview video metadata
- Switched local TypeScript imports to `.ts` specifiers for source-based loading

## [0.1.3] - 2026-03-15

- Added demo video to README and package.json

## [0.1.2] - 2026-03-15

- Updated README docs to match current behavior

## [0.1.1] - 2026-03-14

- Extension tools (web_search, fetch_content, etc.) now available in side chat
- Animated spinner while waiting for response
- Escape interrupts streaming; closes when idle
- Reopening restores the previous side chat conversation
- Alt+R re-forks from latest main context; Alt+N starts empty
- Fixed footer hints clipped by overlay height

## [0.1.0] - 2026-03-12

Initial release.

- Fork current conversation into a temporary side chat overlay
- Read-only mode by default, toggle to edit mode with Ctrl+T
- `peek_main` tool to view main agent's recent activity
- File overlap warnings when side chat tries to modify files main has touched
- Keyboard shortcuts: Alt+/ to open/toggle focus, Esc to close
- Bash write path detection for overlap warnings
