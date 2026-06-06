# dotfiles-tmux

My personal [tmux](https://github.com/tmux/tmux) configuration — a Rosé Pine–flavored
setup with vim-style navigation, sensible defaults, and a clean status bar.

Terminal-agnostic: works out of the box on GNOME Terminal / Ptyxis, kitty, Alacritty,
and any other true-color terminal.

## Highlights

- **Prefix** remapped to `Ctrl+Space` (frees up `Ctrl+b`)
- **vim-style pane navigation** (`prefix h/j/k/l`) + [vim-tmux-navigator] for seamless
  movement between Vim/Neovim splits and tmux panes
- **Splits & new windows keep the current path** (`prefix |`, `prefix -`, `prefix c`)
- **Floating scratch popup** terminal (`prefix p`)
- **Toggle synchronized input** across panes (`prefix y`)
- True color (`Tc`) + undercurl passthrough, 50k-line history, mouse on, OSC 52
  system-clipboard yank
- vi-mode copy with `v` / `V` / `Ctrl-v` and vim-like search
- Auto-save/restore of sessions via [tmux-resurrect] + [tmux-continuum]

> **On the prefix:** the config declares the prefix as `Ctrl+Space`. On my own
> machine I actually trigger it from **Caps Lock**, remapped to **F13** at the OS
> level and configured to behave like a modifier key rather than a toggle — so in
> practice it acts like an extra `Ctrl`. That remap lives *outside* tmux, so on your
> setup `Ctrl+Space` works as-is; change `set -g prefix` if you'd prefer something else.

## Requirements

- tmux **3.0+** (developed on 3.5a)
- A true-color terminal (most modern terminals qualify)
- [TPM] (tmux Plugin Manager) for the plugins
- Optional: a Nerd Font for the status-bar glyphs to render crisply

## Install

```sh
# 1. Get the config
git clone https://github.com/sami-ennedoui/dotfiles-tmux.git
ln -s "$PWD/dotfiles-tmux/.tmux.conf" ~/.tmux.conf   # or just copy it

# 2. Install TPM (plugin manager)
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# 3. Start tmux, then install plugins with: prefix + I  (Ctrl+Space, then Shift+i)
tmux
```

Reload after edits with `prefix r`.

## Plugins

| Plugin | Purpose |
| --- | --- |
| [TPM] | Plugin manager |
| [tmux-resurrect] | Save/restore sessions, windows, panes |
| [tmux-continuum] | Continuous + automatic resurrect (every 15 min) |
| [vim-tmux-navigator] | Unified `Ctrl-h/j/k/l` navigation with Vim |

[TPM]: https://github.com/tmux-plugins/tpm
[tmux-resurrect]: https://github.com/tmux-plugins/tmux-resurrect
[tmux-continuum]: https://github.com/tmux-plugins/tmux-continuum
[vim-tmux-navigator]: https://github.com/christoomey/vim-tmux-navigator
