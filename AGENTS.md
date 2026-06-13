# Tmux Configuration

## Directory Structure

```
~/.config/tmux/
├── tmux.conf                        # Entry point: options, keybinds, plugins, theme
├── conf.d/
│   └── local.conf                   # Platform-specific overrides (WSL)
└── plugins/                         # TPM-managed plugins (git-ignored)
    ├── tpm/
    ├── tmux-sensible/
    ├── tmux-yank/
    ├── tmux-prefix-highlight/
    └── tmux/                        # Catppuccin installs here
```

## Plugin Manager: TPM (Tmux Plugin Manager)

- Bootstrapped via a single `run` directive at the bottom of `tmux.conf`
- Plugins declared with `set -g @plugin '...'` above the `run` line
- Install/update: `prefix + I` (capital i); uninstall: `prefix + Alt + u`
- Clean removed plugins: `prefix + Alt + u`
- Plugin directory: `~/.config/tmux/plugins/` (not committed — add to `.gitignore`)

### Adding a plugin

1. Add `set -g @plugin 'user/repo'` (and any `@plugin_variable` options) to `tmux.conf`
2. Run `prefix + I` to install
3. Reload config: `prefix + r`

## Architecture Patterns

### Configuration layering
- `tmux.conf` — platform-agnostic core (options, keybinds, plugins, theme)
- `conf.d/local.conf` — platform-specific overrides (clipboard, environment), sourced at end

### Keybind style
```bash
# Direct bind (no prefix needed): bind -n
bind -n M-Left previous-window

# Prefix-required: bind
bind | split-window -h

# Display message on action:
bind r source-file ~/.config/tmux/tmux.conf \; display "Config reloaded!"
```

### Plugin options
```bash
# Plugin declaration
set -g @plugin 'author/repo'

# Plugin options use @pluginname_ convention
set -g @catppuccin_flavor 'mocha'
```

### Status bar composition (Catppuccin modules)
```bash
set -g status-right "#{E:@catppuccin_status_application}"
set -agF status-right "#{E:@catppuccin_status_cpu}"
set -ag status-right "#{E:@catppuccin_status_session}"
```

- `-ag` appends globally; `-agF` appends with format expansion
- `E:` prefix passes through Catppuccin module format

## Core Settings

| Setting | Value | Rationale |
|---------|-------|-----------|
| `mouse` | on | Click to focus, scroll |
| `default-terminal` | tmux-256color | 24-bit color |
| `escape-time` | 0 | No delay on Esc (Vim/Neovim) |
| `history-limit` | 50000 | Large scrollback buffer |
| `focus-events` | on | Better Vim/Neovim behavior |
| `renumber-windows` | on | Renumber on close (keeps contiguous) |
| `set-titles` | on | Terminal window titles |
| `base-index` | 1 | Windows start at 1 |
| `pane-base-index` | 1 | Panes start at 1 |
| `status-position` | top | Status bar at top |
| `mode-keys` | vi | Vim-style copy mode |
| `update-environment` | DISPLAY SSH_ASKPASS VSCODE_IPC_HOOK_CLI | Inherit from VS Code terminal |

## Theme: Catppuccin Mocha v2.3.0

- Flavor: `mocha`
- Window status style: `rounded`
- Status modules: application, CPU, session, battery
- Pinned to v2.3.0 tag for stability

### Changing theme
```bash
# In tmux.conf:
set -g @catppuccin_flavor 'latte'   # or frappe, macchiato, mocha
set -g @catppuccin_window_status_style 'rounded'  # or basic
```

## Platform Overrides (conf.d/local.conf)

### WSL
- Clipboard via `clip.exe` (Windows)
- `set-clipboard on` for interop
- No systemd — tmux auto-attach handled in `~/.zshrc`

### Adding a new platform override
1. Create `conf.d/<platform>.conf`
2. Source it with a selector or keep separate branches

## Keybinds Reference

### Prefix
- Default: `C-b` (not remapped in this config)

### Window Management
| Key | Action |
|-----|--------|
| `prefix + c` | New window |
| `prefix + ,` | Rename window |
| `prefix + &` | Kill window |
| `prefix + 1-9` | Switch to window N |
| `prefix + n` | Next window |
| `prefix + p` | Previous window |
| `M-Left` | Previous window (no prefix) |
| `M-Right` | Next window (no prefix) |
| `prefix + w` | Interactive window chooser |

### Pane Management
| Key | Action |
|-----|--------|
| `prefix + \|` | Vertical split (mnemonic: pipe) |
| `prefix + -` | Horizontal split (mnemonic: dash) |
| `prefix + x` | Kill pane |
| `prefix + z` | Zoom/unzoom pane |
| `prefix + o` | Next pane |
| `prefix + ;` | Last pane |
| `prefix + q` | Show pane numbers |
| `prefix + {` / `prefix + }` | Swap pane left/right |
| `M-Up` | Resize pane up by 5 (no prefix) |
| `M-Down` | Resize pane down by 5 (no prefix) |

### Copy Mode (vi-style)
| Key | Action |
|-----|--------|
| `prefix + [` | Enter copy mode |
| `v` | Begin selection |
| `y` | Copy selection and cancel |
| `prefix + p` | Paste buffer |
| `prefix + ]` | Paste (default) |
| `prefix + =` | Choose paste buffer |

### Session Management
| Key | Action |
|-----|--------|
| `prefix + $` | Rename session |
| `prefix + d` | Detach |
| `prefix + S` | New session (prompt) / attach |

### Config
| Key | Action |
|-----|--------|
| `prefix + r` | Reload tmux.conf |
| `prefix + I` | Install TPM plugins |
| `prefix + U` | Update TPM plugins |
| `prefix + Alt + u` | Uninstall removed TPM plugins |

### Misc
| Key | Action |
|-----|--------|
| `prefix + ?` | List all keybinds |
| `prefix + :` | Tmux command prompt |
| `prefix + f` | Find window by name |
| `prefix + t` | Clock |

## Dependencies

System packages required:
- tmux >= 3.3
- Git (for TPM)
- `clip.exe` (WSL clipboard, via `tmux-yank`)
- A Nerd Font (for Catppuccin status icons)

## Maintenance

```bash
# Update plugins
prefix + U

# Install new plugins after adding to tmux.conf
prefix + I

# Clean removed plugins
prefix + Alt + u

# Reload config after editing
prefix + r
```
