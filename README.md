# Agent Top

[![CI](https://github.com/MattFor/agent-top/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/agent-top/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/MattFor/agent-top)](https://github.com/MattFor/agent-top/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A lightweight terminal TUI and Super+Z popup listing live coding agent and local model sessions across one or more machines.

![The graph view while five sample sessions work: a Claude Code session starts two subagents, another waits for approval, a Codex session runs shell commands, and each call appears in the live flow](docs/images/live.gif)

## Features

- **Deeply nested agent trees** — shows arbitrary nesting depth with `├─`/`└─`/`│ ` connectors across subagents, workflows, and child agent processes across providers (directory subagent trees, thread/conversation subagent graphs, and process trees); collapse/expand subtrees with `x` or `Space`.
- **Broad agent support (zero setup)** — Claude Code (`C`), Codex (`X`), Copilot CLI (`P`), Cursor Agent (`U`), Antigravity / Gemini CLI (`G`), Mistral Vibe (`V`), OpenCode (`O`), Aider (`D`), local model servers (`L`: Ollama, llama-server, vLLM, mlx_lm, Tabby — shown only while computing), plus Goose, Crush, Amp, Cline, Kimi, Kiro, Qwen, Open Interpreter, Junie and more.
- **View modes (`v` / `g`)** — switch between `tree` (default detailed hierarchy), `compact` (one line per session), `wide` (aligned column table), and `graph` (fullscreen topology cards, node inspector, and a live sequence diagram with a lifeline per agent, message and spawn arrows between them, newest at top, each call marked by kind (`$` shell, `¶` read or search, `±` edit, `@` web, `◆` advisor, `»` message, `+` spawn, `○` wait, `●` other) with its tool name coloured and tagged with the time since that agent's previous step, its input/output tokens and the size an edit wrote, a call still waiting on another agent blinking, and each agent's calls, context use and messages under its lifeline; each card's second line shows the current tool call or folder, input/output and cached tokens, context use and its subagents; when the cards don't fit, the list switches to one row per agent, the mouse wheel scrolls it, and the flow becomes one line per event unless `l` keeps the lanes, as many as fit; the inspector fills its spare rows with that agent's recent calls), plus active-only filter (`f`).
- **Live model readout** — a Claude session shows its model from the moment it starts (settings, then each request), not only after the first reply.
- **Model weight classes** — champion models (Fable, Mythos) wear a gold badge while they work, heavyweights (Opus, `-pro`, ultra) show in bold.
- **Multi-host double view (`d` / `--remote` / `--split`)** — watch this machine alongside remote SSH hosts via `agent-top --json`; `d` cycles `off` → `stack` (hosts stacked vertically) → `side` (side-by-side when wide), displaying each remote's own hostname; hosts with nothing running are left out.
- **Plan limits on demand (`s`)** — Claude, Codex, and Copilot quota usage and reset timers.
- **Jump to session (`Enter` / click)** — focuses the session's tmux pane or terminal window.

## Requirements

Python 3.11+ (stdlib only). Optional desktop popup helpers: XFCE with `xfce4-terminal`, `wmctrl`, `xdotool`, `xprop`, `xwininfo`, `xrandr`.

## Install

`./install` copies `agent-top` and `agent-top-toggle` into `~/.local/bin`, binds **Super+Z** to the compact popup, and binds **Super+Shift+Z** to the fullscreen flow & communication graph (`agent-top-toggle --full`).

## Usage

```sh
agent-top                                      # interactive TUI
agent-top --once                               # one snapshot to stdout
agent-top --json                               # JSON snapshot (used by remote polling)
agent-top --mode graph                         # fullscreen topology + live message/spawn flow diagram
agent-top --split --remote user@otherbox       # stacked multi-host view
agent-top --split side --remote user@otherbox  # side-by-side multi-host view
agent-top --selftest                           # run self-tests
agent-top -h                                   # options
```

### Keys

| Key              | Action                                    |
|------------------|-------------------------------------------|
| v                | cycle view mode (tree/compact/wide/graph) |
| g                | toggle fullscreen flow & comms graph      |
| Tab              | filter flow diagram (all/comms/selected)  |
| l                | flow lanes and arrows even when crowded   |
| f                | toggle active-only filter                 |
| d                | cycle multi-host split (off/stack/side)   |
| x / Space        | collapse or expand selected subtree       |
| t                | topic instead of the session name         |
| m                | model and effort                          |
| c                | run time                                  |
| a                | current tool call                         |
| i                | tokens                                    |
| s                | plan limits                               |
| ?                | key help                                  |
| ↑↓ / j k / wheel | select                                    |
| wheel on a log   | scroll the graph's recent calls or flow   |
| PgUp / PgDn      | scroll the log last used                  |
| End              | both logs back to live                    |
| Enter            | jump to the session                       |
| click            | select, copy the session ID               |
| double-click     | jump to the session                       |

### Multi-host config

Toggles and optional remote hosts live in `~/.config/agent-top/config.json`:

```json
{
  "remotes": [
    "user@workstation",
    {
      "name": "server",
      "cmd": ["ssh", "-o", "BatchMode=yes", "server", "~/.local/bin/agent-top --json"]
    }
  ]
}
```

A remote that calls itself `localhost` is shown under its `name`. On Android, agent-top runs in Termux; when the agents run inside a proot-distro, point `HOME` at its root in the remote command: `HOME=$PREFIX/var/lib/proot-distro/containers/ubuntu/rootfs/root ~/.local/bin/agent-top --json`.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
