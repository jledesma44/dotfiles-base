# Claude Instructions for this repo

## Repository overview

Base dotfiles shared by every machine (macOS and Arch Linux), managed with [dotbot](https://github.com/anishathalye/dotbot).

- Part of a three-repo setup, cloned side by side under `~/.dotfiles/`:
  - `base/` (this repo, dotfiles-base): shell, git, tmux, nvim, kitty, bat, scripts and wallpaper common to all machines
  - `macos/` (dotfiles-macos): macOS-only configs
  - `archlinux/` (dotfiles-archlinux): Arch configs, one subfolder per machine
- `install.conf.yaml` + `./install` install the base only; the OS repos run this installer first
- Only put things here that work on both macOS and Arch

## Commits

- Never add `Co-Authored-By` or any Claude attribution lines to commit messages.

## Conventions

- No emojis in code unless explicitly requested
- No explanatory comments unless asked
- Follow existing patterns; keep changes minimal and focused
- `dotbot/` is a git submodule (vendored tool); never modify its contents
- Dotbot yaml: 2-space indentation; shell script paths are relative to the repo root (e.g. `1.Scripts/foo.zsh`)
