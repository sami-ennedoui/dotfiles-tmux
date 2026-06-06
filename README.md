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
> machine I trigger it from **Caps Lock**, remapped to **F13** at the OS level so it
> behaves like a modifier rather than a toggle. Because many bindings are *repeatable*
> (`bind -r`, with a 1.5 s `repeat-time`), I can keep my hand on the prefix and fire
> several commands in a row — jump across windows by number, or resize a pane with
> `H/J/K/L` — without re-pressing it each time. The Caps remap lives *outside* tmux, so
> `Ctrl+Space` works as-is on any setup; change `set -g prefix` to taste.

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

## Keybindings

Prefix is `Ctrl+Space` (shown as `prefix` below). Keys marked † are **repeatable** —
after one `prefix` press you can keep tapping them for ~1.5 s (`repeat-time`) without
re-pressing the prefix, so you can resize a pane or hop across several windows in one go.

### General

| Keys | Action |
| --- | --- |
| `prefix r` | Reload the config |
| `prefix p` | Floating scratch terminal (popup) |
| `prefix z` | Zoom / unzoom the current pane |
| `prefix y` | Toggle synchronized input across all panes |

### Panes

| Keys | Action |
| --- | --- |
| `prefix \|` | Split into left/right panes (keeps cwd) |
| `prefix -` | Split into top/bottom panes (keeps cwd) |
| `prefix h` / `j` / `k` / `l` | Move focus left / down / up / right |
| `prefix H` / `J` / `K` / `L` † | Resize pane left / down / up / right |
| `prefix <` / `>` | Swap the pane up / down the stack |
| `prefix g` | Pull another window in as a side-by-side pane |
| `prefix G` | Pull another window in as a stacked pane |
| `prefix !` † | Break the current pane out into its own window |
| `Ctrl-h` / `Ctrl-j` / `Ctrl-k` / `Ctrl-→` | Seamless focus between Vim/Neovim splits and tmux panes |

### Windows

| Keys | Action |
| --- | --- |
| `prefix c` | New window (keeps cwd) |
| `prefix Tab` † / `prefix ]` † | Next window |
| `prefix Shift+Tab` † / `prefix [` † | Previous window |
| `prefix 0`–`9` † | Jump straight to window _N_ |
| `prefix R` | Rename the current window (`Shift+r`) |
| `prefix ,` / `.` † | Move current window left / right |

### Sessions

| Keys | Action |
| --- | --- |
| `prefix S` | Pick a session from a list |
| `prefix N` | Create a new named session |
| `prefix X` | Kill the current session (asks to confirm) |

### Copy mode (vi keys)

| Keys | Action |
| --- | --- |
| `prefix Enter` | Enter copy mode |
| `v` / `V` / `Ctrl-v` | Start selection / select line / block (rectangle) select |
| `y` | Copy selection to the system clipboard and exit |
| `H` / `L` | Jump to start / end of line |
| `/` / `?` | Search forward / backward |
| `Esc` | Cancel |
| mouse drag | Copy the dragged selection (selection stays put) |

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
