# Categorized emoji picker for Wayland

[Leer en español](README.es.md)

A fast, persistent emoji picker for Wayland, inspired by the category-based
pickers found on Windows, Android and iOS. It uses Rofimoji's emoji database,
but renders its own GTK interface instead of opening Rofi.

## Features

- Fixed category bar with monochrome Nerd Font icons.
- More than 1,900 emojis in one continuously scrollable view.
- The active category and title follow the scroll position.
- Click a category icon to jump directly to that section.
- Click an emoji to type it into the previously focused application.
- Keeps keyboard focus and the text caret in the original application.
- Insert several emojis without reopening the picker; use the same shortcut to
  show or hide it.
- Optional resident mode: GTK and every emoji widget are built once, making
  subsequent openings nearly instant.
- Automatic English and Spanish interface selection.
- Dark styling designed to fit naturally into Wayland desktops.

## How it works

`emoji-picker` is the GTK application. In resident mode it stays hidden in the
background with its interface preloaded. `emoji-picker-show` is a tiny shell
client that sends a `toggle` command through a Unix socket. If the resident
process is missing, the client starts it automatically.

Rofimoji itself is not launched. The picker reads the CSV files distributed by
Rofimoji, which remains a data dependency. It detects system, local, `pip` and
`pipx` installations on common Linux layouts.

## Compatibility

This application requires Wayland and a compositor implementing the Layer
Shell protocol. It is expected to work with:

- Hyprland
- Sway and other wlroots-based compositors, including River, Wayfire and labwc
- Niri
- KDE Plasma on Wayland
- Mir-based compositors when `zwlr_layer_shell_v1` is enabled

It does **not** currently support GNOME on Wayland or X11 desktops because GTK
Layer Shell cannot operate there. See the upstream
[GTK Layer Shell compatibility notes](https://github.com/wmww/gtk-layer-shell#supported-desktops).

## Dependencies

Required at runtime:

- Python 3
- GTK 3 and PyGObject/GObject Introspection
- GTK Layer Shell with Python introspection data
- [Rofimoji](https://github.com/fdw/rofimoji), used as the emoji database
- `wtype`, used to type into the previously focused Wayland application
- `nc` or `ncat` with Unix socket support
- JetBrainsMono Nerd Font
- Noto Color Emoji

### Arch Linux

```bash
sudo pacman -S --needed python python-gobject gtk3 gtk-layer-shell \
  rofimoji wtype openbsd-netcat ttf-jetbrains-mono-nerd noto-fonts-emoji
```

### Debian and Ubuntu

Package names can vary slightly between releases:

```bash
sudo apt update
sudo apt install python3 python3-gi gir1.2-gtk-3.0 \
  gir1.2-gtk-layer-shell-0.1 wtype netcat-openbsd \
  fonts-noto-color-emoji pipx
pipx install rofimoji
```

Install a patched JetBrains Mono font from the official
[Nerd Fonts releases](https://github.com/ryanoasis/nerd-fonts/releases) if your
distribution does not provide one.

### Fedora

```bash
sudo dnf install python3 python3-gobject gtk3 gtk-layer-shell \
  wtype nmap-ncat google-noto-emoji-color-fonts pipx
pipx install rofimoji
```

You may also need to install JetBrainsMono Nerd Font manually from the official
Nerd Fonts releases.

### Other distributions

Install the dependencies listed above using your package manager, then install
Rofimoji with your package manager or:

```bash
pipx install rofimoji
```

If Rofimoji is stored in an unusual location, point the picker at the directory
containing its category CSV files:

```bash
export ROFIMOJI_DATA_DIR=/path/to/rofimoji/data
```

## Installation

```bash
git clone https://github.com/alexbuzon10/Selector-de-emojis-para-Rofi.git
cd Selector-de-emojis-para-Rofi
install -Dm755 emoji-picker "$HOME/.local/bin/emoji-picker"
install -Dm755 emoji-picker-show "$HOME/.local/bin/emoji-picker-show"
```

Make sure `$HOME/.local/bin` is in your `PATH`, or use the absolute paths shown
in the compositor examples below.

## Compositor setup

The recommended setup starts the resident process once per graphical session
and binds a key to `emoji-picker-show`.

### Hyprland

Add this to `~/.config/hypr/hyprland.conf`:

```ini
exec-once = $HOME/.local/bin/emoji-picker --daemon
bind = SUPER, period, exec, $HOME/.local/bin/emoji-picker-show
```

For a Lua-based Hyprland configuration:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd(os.getenv("HOME") .. "/.local/bin/emoji-picker --daemon")
end)

hl.bind("SUPER + period", hl.dsp.exec_cmd(
    os.getenv("HOME") .. "/.local/bin/emoji-picker-show"
))
```

Reload with `hyprctl reload`.

### Sway

Add this to `~/.config/sway/config`:

```ini
exec $HOME/.local/bin/emoji-picker --daemon
bindsym $mod+period exec $HOME/.local/bin/emoji-picker-show
```

Reload with `swaymsg reload`.

### Niri

Add the startup command at the top level of `~/.config/niri/config.kdl` and the
binding inside its existing `binds` block:

```kdl
spawn-at-startup "~/.local/bin/emoji-picker" "--daemon"

binds {
    Mod+Period { spawn "~/.local/bin/emoji-picker-show"; }
}
```

Merge the `binds` entry into your existing block rather than creating a second
one.

### KDE Plasma on Wayland

1. Open **System Settings → Autostart** and add
   `$HOME/.local/bin/emoji-picker --daemon` as a login command.
2. Open **System Settings → Keyboard → Shortcuts**, add a command shortcut for
   `$HOME/.local/bin/emoji-picker-show`, and assign your preferred key.

The exact menu names may vary between Plasma versions.

### Other compatible compositors

Start this command once when the graphical session begins:

```bash
$HOME/.local/bin/emoji-picker --daemon
```

Then bind your preferred shortcut to:

```bash
$HOME/.local/bin/emoji-picker-show
```

Consult your compositor's documentation for its autostart and key-binding
syntax. The client also works without explicit autostart, but the first opening
will be slower because it must build the interface.

## Usage

- Scroll with a mouse wheel or touchpad to browse the complete collection.
- Click a top-bar icon to jump to its category.
- Click an emoji to type it into the previously focused application.
- Keep selecting to insert multiple emojis.
- Press the configured shortcut again to hide the picker.
- Keyboard input, including `Esc`, remains in the original application because
  the picker deliberately does not take keyboard focus.

## Language

The interface follows `LANG`. Spanish locales use Spanish; every other locale
currently uses English. Override it when starting the daemon:

```bash
EMOJI_PICKER_LANGUAGE=es emoji-picker --daemon
EMOJI_PICKER_LANGUAGE=en emoji-picker --daemon
```

## Performance

Resident mode trades a small amount of memory for very fast openings. On the
original development machine, the hidden process used roughly 47 MiB of private
memory and 0% CPU while idle. Actual values depend on GTK, fonts and the number
of loaded emojis.

## Customization

The `CSS` constant near the top of `emoji-picker` controls colors, spacing,
fonts, dimensions and hover states. `CATEGORIES` controls category icons, names
and their Rofimoji data files.

After editing the installed script, restart the resident process so it reloads
the code:

```bash
pkill -f '/emoji-picker --daemon'
$HOME/.local/bin/emoji-picker --daemon &
```

## Troubleshooting

### The picker is empty or reports missing Rofimoji data

Check the Rofimoji installation and use `ROFIMOJI_DATA_DIR` if necessary. The
directory must contain files such as `emojis_smileys_emotion.csv`.

### Category icons appear as squares

Install a current JetBrainsMono Nerd Font and refresh the font cache with
`fc-cache -f`.

### Emojis are monochrome or missing

Install Noto Color Emoji and restart the GTK application.

### The shortcut does nothing

Run both components from a terminal and inspect their output:

```bash
$HOME/.local/bin/emoji-picker --daemon
$HOME/.local/bin/emoji-picker-show
```

Also verify that `nc` or `ncat`, `wtype`, and the runtime socket exist:

```bash
command -v nc || command -v ncat
command -v wtype
ls "${XDG_RUNTIME_DIR:-/tmp}/emoji-picker.sock"
```

### The window never appears

Confirm that the session is Wayland and that the compositor supports Layer
Shell. GNOME Wayland and X11 are not supported by the current implementation.
