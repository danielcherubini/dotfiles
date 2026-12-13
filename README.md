# Dotfiles

Personal dotfiles for Fedora / Arch / Debian-based systems, linked with
[dotbot](https://github.com/anishathalye/dotbot).

## Install

```sh
git clone --recurse-submodules git@github.com:danielcherubini/dotfiles.git ~/dotfiles
cd ~/dotfiles
./install
```

`./install` detects your distro, installs the package list for it, links every
config via dotbot, installs the zsh plugins and bundled fonts, builds
libinput-config, and sets zsh as the login shell. It is safe to re-run.

### Options

| Flag | Effect |
| --- | --- |
| `--dry-run` | Show what would happen, change nothing |
| `--no-packages` | Skip package installation, just wire up configs |
| `--no-shell` | Keep the current login shell |
| `--duxlabs` | Also install the Dux desktop (DMS) for niri + ghostty |

Any other arguments are forwarded to dotbot, e.g. `./install --verbose`.

`--duxlabs` installs in headless mode and deliberately omits
`--replace-configs`, so it will not overwrite the configs in this repo.

## Layout

Config lives in a directory per application; the mapping from those
directories to their real locations is declared in `install.conf.yaml`.
`dotbot/` is a git submodule.