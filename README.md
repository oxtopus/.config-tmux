# Tmux Config

Personal tmux configuration managed with [TPM](https://github.com/tmux-plugins/tpm).

## Docs

| File | Purpose |
|------|---------|
| [AGENTS.md](AGENTS.md) | Architecture, settings, plugin details, conventions for modifying this config |
| [CHEATSHEET.md](CHEATSHEET.md) | Keybindings quick reference (prefix = `C-b`) |

## Quick Start

```bash
# Install plugins on first launch
tmux   # then press C-b I
```

Once plugins are installed, the config is active immediately.

## Theme

[Catppuccin Mocha](https://github.com/catppuccin/tmux) (v2.3.0) with rounded window status style. Status bar at top with application, CPU, session, and battery modules.

## Platform Overrides

`conf.d/local.conf` contains WSL-specific settings (clipboard via `clip.exe`). For native Linux, replace with `xsel` or `wl-clipboard` bindings.

## Maintenance

```bash
C-b I         # Install new plugins
C-b U         # Update plugins
C-b Alt + u   # Clean removed plugins
C-b r         # Reload config after editing
```

> For the full plugin inventory, configuration conventions, and detailed keybind tables, see [AGENTS.md](AGENTS.md).
