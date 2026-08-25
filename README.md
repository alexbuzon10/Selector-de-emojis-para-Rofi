# Selector de emojis para Hyprland

Selector de emojis compacto para Wayland, inspirado en los paneles de Windows,
Android e iOS. Utiliza la base de datos de Rofimoji, pero presenta los emojis en
una interfaz GTK propia con navegación continua por categorías.

## Características

- Barra superior fija con categorías e iconos de Nerd Font.
- Más de 1.900 emojis en una única vista con desplazamiento continuo.
- El nombre y la categoría activa se actualizan mientras haces scroll.
- Los iconos superiores permiten saltar directamente a cualquier categoría.
- Al pulsar un emoji se escribe en la ventana donde estaba el cursor.
- El selector permanece abierto para insertar varios emojis y se oculta con
  `Esc`.
- Modo residente opcional para que el panel aparezca prácticamente al instante.
- Estética oscura integrada con escritorios Hyprland.

## Dependencias

- Python 3
- GTK 3 y PyGObject
- gtk-layer-shell
- Rofimoji, utilizado como fuente de la base de datos
- wtype
- netcat con soporte para sockets Unix
- JetBrainsMono Nerd Font
- Noto Color Emoji

En Arch Linux pueden instalarse con:

```bash
sudo pacman -S --needed python python-gobject gtk3 gtk-layer-shell \
  rofimoji wtype openbsd-netcat ttf-jetbrains-mono-nerd noto-fonts-emoji
```

## Instalación

Clona el repositorio y copia los dos ejecutables:

```bash
git clone https://github.com/alexbuzon10/Selector-de-emojis-para-Rofi.git
cd Selector-de-emojis-para-Rofi
install -Dm755 emoji-picker ~/.local/bin/emoji-picker
install -Dm755 emoji-picker-show ~/.local/bin/emoji-picker-show
```

## Configuración de Hyprland

Añade el proceso residente al inicio y asigna el atajo que prefieras. Por
ejemplo, para abrirlo con `Super + .` en `hyprland.conf`:

```ini
exec-once = $HOME/.local/bin/emoji-picker --daemon
bind = SUPER, period, exec, $HOME/.local/bin/emoji-picker-show
```

Si utilizas la configuración Lua de Hyprland:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd(os.getenv("HOME") .. "/.local/bin/emoji-picker --daemon")
end)

hl.bind("SUPER + period", hl.dsp.exec_cmd(
    os.getenv("HOME") .. "/.local/bin/emoji-picker-show"
))
```

Recarga Hyprland después de guardar la configuración:

```bash
hyprctl reload
```

## Uso

- Usa la rueda o el panel táctil para recorrer todos los emojis.
- Pulsa una categoría de la barra superior para saltar hasta ella.
- Pulsa un emoji para escribirlo en la aplicación activa.
- Pulsa `Esc` para ocultar el selector.

El proceso residente mantiene la interfaz precargada. Mientras está oculto no
consume CPU de forma apreciable; el cliente `emoji-picker-show` únicamente
envía la orden para volver a mostrarla.

Si el proceso residente no está funcionando, `emoji-picker-show` lo iniciará
automáticamente antes de abrir el panel.
