# Changelog

## [Unreleased]

### Added

- The split view opens with one line counting the agents on every host it shows.
- Messages agents send each other through shared-compute show as arrows in the graph, between hosts too.
- Claude Code advisor calls show in the graph's flow with the model asked, once the advice is back.
- Each call in the graph's flow has a mark for its kind: shell, read, edit, web, advisor, message, spawn or wait. Tool names are coloured there and in the inspector's recent calls.
- Edits and writes show the size they wrote beside their tokens.
- A call that waits on another agent or on you blinks while it runs.

### Changed

- The graph's flow lists the newest events at the top.

### Fixed

- A Claude session's model and effort change as soon as `/model` or `/effort` is run, not at its next request.
- Super+Shift+Z turns the Super+Z popup into the graph instead of opening a second window, and Super+Z turns it back. Pressing the key for the view on screen hides it.

## [0.2.1] - 02:06 CET 29-11-2026

### Changed

- The split view leaves out remote hosts with nothing running, and hosts that cannot be reached.

### Fixed

- Runs on Android in Termux, so a phone can be one of the remote hosts.
- A remote host that calls itself `localhost` is labelled with its configured name.

## [0.2.0] - 21:17 CET 28-11-2026

### Added

- Fullscreen graph view (`g`, Super+Shift+Z): agent cards, an inspector with the selected agent's recent calls, and a live flow diagram with a lifeline per agent, message and spawn arrows between them, and tool calls as dots tagged with step time and tokens.
- Claude sessions show their model from the moment they start. The strongest models get a gold badge while they work.
- With many agents the graph lists one row per agent, the mouse wheel scrolls it, and the flow shows one line per event. `l` keeps the lanes anyway.
- Headless `claude -p` workers and Vibe sessions are listed.

### Fixed

- Flow arrows always end on the agent they point at, at any window size.
- Toggles pressed in the fullscreen graph window are saved.
- Copilot token use is read again.
- Text in Chinese, Japanese and Korean lines up and truncates correctly.
- The Super+Z popup stays inside the screen's work area on multi-monitor setups.

## [0.1.2] - 02:20 CET 17-11-2026

### Changed

- Released under the MIT licence.
- Python 3.11 or newer is required.

## [0.1.1] - 09:01 CET 16-11-2026

### Fixed

- `install` copies through existing `~/.local/bin` symlinks instead of replacing them with plain files, so a symlinked install keeps updating the file it points at.

## [0.1.0] - 08:24 CET 16-11-2026

### Added

- Super+Z popup listing the Claude Code, Codex, Copilot, Cursor and local model sessions open right now, with their subagents and token use; Enter or a click jumps to the session's tmux pane.

### Fixed

- Cursor sessions started as `agent` (not `cursor-agent`) are listed.

[0.2.1]: https://github.com/MattFor/agent-top/releases/tag/v0.2.1
[0.2.0]: https://github.com/MattFor/agent-top/releases/tag/v0.2.0
[0.1.2]: https://github.com/MattFor/agent-top/releases/tag/v0.1.2
[0.1.1]: https://github.com/MattFor/agent-top/releases/tag/v0.1.1
[0.1.0]: https://github.com/MattFor/agent-top/releases/tag/v0.1.0
