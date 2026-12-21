# Changelog

## [Unreleased]

### Changed

- A remote host where no session works or waits is polled every 15 seconds, a busy one every 3 seconds as before.
- The popup stops all scans and remote polls while it is minimised or fully behind another window. This needs `xwininfo`; without it the popup works as before.

### Fixed

- Two quick presses of Super+Z open one window, not two.
- A `shared-compute` call that takes too long no longer leaves a stopped process behind on Android.

## [0.5.0] - 21:56 CET 08-12-2026

### Added

- Copilot sessions show live tool calls, permission waits, turn completion and errors from their session event logs.
- Codex, Cursor, Antigravity and Mistral Vibe sessions track waiting prompts, turn completion and errors alongside Claude Code.
- `--json` snapshots include `changed`, `error`, `turn_end` and `log` fields for all six supported agents so downstream tools can follow state changes directly.
- Cursor `CallDynamicTool` and Antigravity `call_mcp_tool` calls unwrap to their underlying tool names in activity lines and the graph's flow.

### Fixed

- Codex tool activity lines read the call input when present instead of showing only `exec`.
- Antigravity sessions stay busy for up to 10 minutes during long generations instead of dropping to idle after 2 minutes. A quiet timeout no longer reports a turn end.
- Parallel Antigravity tool calls keep showing the active tool until the batch finishes, skipping `update_steps` when another tool runs alongside it.
- Antigravity JSON-quoted tool arguments decode cleanly in tool labels, `call_mcp_tool` unwrapping and question prompts.
- Multiple Antigravity sessions without `--conversation` pair stably to their processes by start time instead of swapping session IDs as transcripts update.

## [0.4.3] - 00:06 CET 06-12-2026

### Fixed

- The header counts running subagents too, so `live`, `work` and `wait` match the rows in the list. Before, only top-level sessions were counted.
- Control characters in topics, file names, mesh messages and remote hosts no longer reach the terminal.

## [0.4.2] - 01:53 CET 01-12-2026

### Fixed

- A Mistral Vibe subagent's lockfile shares its parent's process; the top-level session's lock now keeps the pid, so a running Vibe subagent nests under its parent as a card instead of relabelling the parent. (Announced in v0.4.1, actually in this release.)
- shared-compute tool detection matches whole name segments, so a similarly named tool is no longer mistaken for a mesh send.

## [0.4.1] - 01:48 CET 01-12-2026

### Fixed

- A Mistral Vibe subagent shares its parent's process, and its lockfile could win the pid-to-session map, relabelling the parent's card with the child's session id so the child never nested. The top-level session's lockfile now keeps the pid, and a running Vibe subagent nests under its parent as a card.

## [0.4.0] - 01:32 CET 01-12-2026

### Added

- Mistral Vibe sessions show their agent traffic in the graph's flow: an `agents.spawn` call gets a spawn mark naming the child and its task, and `agents.send_message` or a shared-compute send (shell command or MCP tool) gets a message mark.
- A shared-compute message whose sender is no longer running still shows on the receiving session's lane, and the flow reads a day of traffic instead of an hour.

### Fixed

- A Mistral Vibe session no longer flips to idle while it is still generating: an in-progress journal turn stays busy as long as the session's lockfile process is alive, even when the journal is quiet for minutes.

## [0.3.1] - 23:32 CET 30-11-2026

### Fixed

- A Mistral Vibe session no longer shows as working after it stops: its state now follows the session journal's turn status, not the session index, which goes stale.

## [0.3.0] - 22:16 CET 30-11-2026

### Added

- The split view opens with one line counting the agents on every host it shows.
- Messages agents send each other through shared-compute show as arrows in the graph, between hosts too.
- Claude Code advisor calls show in the graph's flow with the model asked, once the advice is back.
- Each call in the graph's flow has a mark for its kind: shell, read, edit, web, advisor, message, spawn or wait. Tool names are coloured there and in the inspector's recent calls.
- Edits and writes show the size they wrote beside their tokens.
- A call that waits on another agent or on you blinks while it runs.
- A click on a session copies its ID for the agent's resume command, or its shared-compute address when it has none. The copy works in X11 terminals, in tmux and over ssh.
- Subagent cards can be selected by click or keyboard, each with its own inspector and recent calls. In the graph's flow, a subagent's lane is marked and names its parent.
- The graph's flow and the inspector's recent calls scroll with the wheel or PgUp and PgDn. A scrolled log holds still and says so; End brings both back to live.
- A Claude session billed to an API key, not to the plan's limits, says `api key` on its card and in the inspector.
- An agent started by a shell command, such as a script that runs `claude -p`, gets a spawn arrow from its parent in the graph's flow.

### Changed

- The graph's flow lists the newest events at the top.
- A double click jumps to a session's terminal. A single click only selects it. Agent Top stays open after a jump.
- The wheel over the graph's cards selects the previous or next one, like `j` and `k`.
- The inspector's recent calls have the colours of the same calls in the flow.

### Fixed

- A Claude session's model and effort change as soon as `/model` or `/effort` is run, not at its next request.
- Super+Shift+Z turns the Super+Z popup into the graph instead of opening a second window, and Super+Z turns it back. Pressing the key for the view on screen hides it.
- `-h` and `--help` print the usage instead of crashing when the output is not a terminal. An unknown option prints the usage instead of starting the TUI.
- A Mistral Vibe session's tool calls show in the graph's flow and the inspector's recent calls, read from its session journal.
- The popup's session list scrolls with the selection when it is longer than the window.
- Short usage checks that other tools run, such as `agy -p /credits`, no longer show up as sessions.
- An agent started through a wrapper, such as `timeout 1800 claude -p` or the npm `codex exec`, shows as one card instead of two.
- Detached agents started by a Claude Code session now nest under that session instead of showing as top-level sessions.
- A headless agent that a session started stays listed while it waits, instead of disappearing until it works again.
- Message arrows in the graph's flow stay on their agents' lanes when lanes come and go. A message from or to an agent with no lane, such as an Antigravity background task, ends at the edge of the lanes with its name.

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

[0.5.0]: https://github.com/MattFor/agent-top/releases/tag/v0.5.0
[0.4.3]: https://github.com/MattFor/agent-top/releases/tag/v0.4.3
[0.4.2]: https://github.com/MattFor/agent-top/releases/tag/v0.4.2
[0.4.1]: https://github.com/MattFor/agent-top/releases/tag/v0.4.1
[0.4.0]: https://github.com/MattFor/agent-top/releases/tag/v0.4.0
[0.3.1]: https://github.com/MattFor/agent-top/releases/tag/v0.3.1
[0.3.0]: https://github.com/MattFor/agent-top/releases/tag/v0.3.0
[0.2.1]: https://github.com/MattFor/agent-top/releases/tag/v0.2.1
[0.2.0]: https://github.com/MattFor/agent-top/releases/tag/v0.2.0
[0.1.2]: https://github.com/MattFor/agent-top/releases/tag/v0.1.2
[0.1.1]: https://github.com/MattFor/agent-top/releases/tag/v0.1.1
[0.1.0]: https://github.com/MattFor/agent-top/releases/tag/v0.1.0
