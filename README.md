# rofi-vaultwarden

Keyboard-first **Vaultwarden / Bitwarden manager** built with `rofi` and [`rbw`](https://github.com/doy/rbw) for Wayland/Hyprland.

## Features
- Search and **autofill** (`username` + `Tab` + `password`) via `wtype`
- **Copy** password via `wl-copy`
- **Edit** password, username, or both (preserves existing notes when editing password)
- **Add** new logins (`Name → Username → URL → Password`)
- **Delete** entries with confirmation prompt
- **Sync** vault with Vaultwarden
- Includes a frosted dark-glass `rofi` theme (`menu.rasi`) with HJKL navigation for list menus

## Shortcuts inside the menu
| Key | Action |
|---|---|
| `Enter` | Autofill (`username` + `Tab` + `password`) |
| `Ctrl + c` | Copy password to clipboard |
| `Ctrl + e` | Edit password, username, or both |
| `Ctrl + n` | Add a new login |
| `Delete` / `Ctrl + d` | Delete entry (with confirmation) |
| `Ctrl + s` | Sync vault |

## Setup
```bash
install -Dm755 pw-menu.sh ~/.config/hypr/scripts/pw-menu.sh
install -Dm755 rbw-pw-editor ~/.local/bin/rbw-pw-editor
install -Dm644 menu.rasi ~/.config/rofi/menu.rasi
```

Example Hyprland Lua bind:
```lua
hl.bind("SUPER + ALT + P", hl.dsp.exec_cmd("env PATH=$HOME/.local/bin:$PATH $HOME/.config/hypr/scripts/pw-menu.sh type"))
hl.bind("SUPER + ALT + SHIFT + P", hl.dsp.exec_cmd("env PATH=$HOME/.local/bin:$PATH $HOME/.config/hypr/scripts/pw-menu.sh copy"))
```

## Requirements
- `rbw` (configured & logged in)
- `rofi` (2.0+ Wayland)
- `jq`
- `wtype` & `wl-copy`
