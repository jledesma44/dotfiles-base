# dotfiles-base

Base dotfiles shared by all of my machines, on both macOS and Arch Linux. Managed with [dotbot](https://github.com/anishathalye/dotbot).

These dotfiles are split into three repos, cloned side by side under `~/.dotfiles/`:

| Folder | Repo | What it holds |
| --- | --- | --- |
| `base/` | [dotfiles-base](https://github.com/jledesma44/dotfiles-base) (this repo) | Configs and setup shared by every machine |
| `macos/` | [dotfiles-macos](https://github.com/jledesma44/dotfiles-macos) | macOS-only configs |
| `archlinux/` | [dotfiles-archlinux](https://github.com/jledesma44/dotfiles-archlinux) | Arch Linux configs, one folder per machine |

A machine clones `base` plus its OS repo. The macOS and Arch installers run this repo's installer first, then their own setup.

## What's included

| Path | Linked to |
| --- | --- |
| `zshrc`, `zshenv`, `bashrc` | `~/.zshrc`, `~/.zshenv`, `~/.bashrc` |
| `gitconfig` | `~/.gitconfig` |
| `tmux.conf` | `~/.tmux.conf` |
| `nvim/` | `~/.config/nvim` |
| `kitty/` | `~/.config/kitty` |
| `bat/` | `~/.config/bat` |
| `bin/` | `~/.local/bin` |
| `wallpaper/` | `~/Pictures/wallpaper` |

Setup scripts in `1.Scripts/`, run in this order by `./install`:

1. `base_pkg_install.zsh`: installs the packages in `2.Package-lists/` with pacman (Arch) or apt (Debian). On macOS it skips this, since Homebrew handles packages. On Omarchy it skips the full system update, since `omarchy-update` handles that.
2. `setup_ohmyzsh.zsh`: installs oh-my-zsh.
3. `setup_tpm.zsh`: installs the tmux plugin manager.
4. `install_neovim_latest.zsh`: installs the latest Neovim.
5. `setup-github-ssh-keys.zsh`: walks through creating a GitHub SSH key.

## Install

Clone into `~/.dotfiles/base`. The folder must be named `base` for the macOS and Arch installers to find it.

```sh
mkdir -p ~/.dotfiles && cd ~/.dotfiles
git clone --recursive https://github.com/jledesma44/dotfiles-base.git base
```

You normally don't run base on its own: `./macos/install` or `./archlinux/install <machine>` runs it for you. To install only base:

```sh
cd ~/.dotfiles
./base/install
```

Run it in your own terminal: the setup scripts ask for your `sudo` password and ask questions along the way. Running it again is safe.

## Updating

```sh
git -C ~/.dotfiles/base pull
```

Configs are symlinked, so changes apply right away. Open a new terminal to reload the shell.

## Adding to this repo

Only add things here that work on both macOS and Arch. Machine-specific configs go in `dotfiles-macos` or in a machine folder in `dotfiles-archlinux`.

To add a new config, put it in this repo and add a line under `link:` in `install.conf.yaml`, then rerun `./install`.
