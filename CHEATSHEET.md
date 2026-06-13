# Tmux Cheatsheet

> **Prefix:** `C-b` — all `prefix` keys are `C-b` + the key shown.

---

## Sessions

| Key | Action |
|-----|--------|
| `prefix + d` | Detach from session |
| `prefix + $` | Rename session |
| `prefix + S` | New session / attach |
| `prefix + s` | Interactive session chooser |
| `prefix + (` / `prefix + )` | Previous / next session |

## Windows

| Key | Action |
|-----|--------|
| `prefix + c` | New window |
| `prefix + ,` | Rename window |
| `prefix + &` | Kill window |
| `prefix + 1-9` | Switch to window N |
| `prefix + n` | Next window |
| `prefix + p` | Previous window |
| `prefix + w` | Window chooser |
| `prefix + f` | Find window by name |
| `M-Left` | Previous window (no prefix) |
| `M-Right` | Next window (no prefix) |

## Panes

| Key | Action |
|-----|--------|
| `prefix + \|` | Split vertically (pipe) |
| `prefix + -` | Split horizontally (dash) |
| `prefix + x` | Kill pane |
| `prefix + z` | Zoom / unzoom pane |
| `prefix + o` | Next pane |
| `prefix + ;` | Last active pane |
| `prefix + q` | Show pane numbers |
| `prefix + {` | Swap pane left |
| `prefix + }` | Swap pane right |
| `M-Up` | Resize up by 5 (no prefix) |
| `M-Down` | Resize down by 5 (no prefix) |

## Copy Mode (vi-style)

| Key | Action |
|-----|--------|
| `prefix + [` | Enter copy mode |
| `v` | Begin selection (in copy mode) |
| `y` | Copy selection (in copy mode) |
| `prefix + p` | Paste buffer |
| `prefix + ]` | Paste (default bind) |
| `prefix + =` | Choose paste buffer |

## Config & Plugins

| Key | Action |
|-----|--------|
| `prefix + r` | Reload config |
| `prefix + I` | Install plugins (TPM) |
| `prefix + U` | Update plugins (TPM) |
| `prefix + Alt + u` | Remove unlisted plugins |
| `prefix + ?` | List all keybinds |
| `prefix + :` | Enter command mode |
| `prefix + t` | Show clock |
