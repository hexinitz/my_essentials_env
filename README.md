# essential-env

This repository contains the configurations and tools I use to set up and maintain my Arch Linux environment.

I created it so I don't have to start from scratch or remember every small configuration whenever I reinstall my system or make changes to my setup. It keeps the things I have configured, use regularly, and want to carry forward.

It's not a complete backup of my system, just the essentials of my working environment.

## Repository Structure

```text
essentials_env/
├── arch_packages/
│   ├── explicit.txt
│   └── foreign.txt
├── bash/
│   ├── bash_aliases
│   ├── bash_profile
│   └── bashrc
├── foot/
│   └── foot.ini
├── fuzzel/
│   └── fuzzel.ini
├── git/
│   └── gitconfig
├── optional/
│   └── wallpapers/
├── ssh/
│   └── config
├── sway/
│   ├── config
│   └── statusbar.sh
├── tmux/
│   └── tmux.conf
├── uv/
│   └── uv.toml
└── vscode/
    ├── code_user.json
    └── extensions.txt
```

## What's inside

- **arch_packages** — Lists of installed packages, separated into explicitly installed and foreign packages.
- **bash** — My shell configuration, aliases, and startup files.
- **foot** — Terminal appearance and behavior.
- **fuzzel** — Application launcher settings.
- **git** — Global Git configuration and preferences.
- **optional/wallpapers** — Wallpapers and images I keep around for my desktop.
- **ssh** — SSH client configuration, excluding private keys and credentials.
- **sway** — Window manager configuration and my custom status bar script.
- **tmux** — Terminal sessions, keybindings, and other preferences.
- **uv** — Python package manager configuration.
- **vscode** — Editor settings and a list of installed extensions.

## VS Code Extensions

`extensions.txt` contains the extensions I use in VS Code. It can be used as a reference when setting up the editor on a fresh installation.

To export the current extension list:

```bash
code --list-extensions > extensions.txt
```

To install the extensions from the list, run the following from the `vscode` directory:

```bash
while IFS= read -r ext; do
    [ -n "$ext" ] && code --install-extension "$ext"
done < extensions.txt
```

## Notes

These files reflect my own setup, so some configurations may need adjustments depending on the machine, installed software, or directory structure.

Anything sensitive or machine-specific that shouldn't be public is intentionally kept out.

---

Just the configurations I use, kept in one place for whenever I need them again.
