# Selector de emojis por categorías para Wayland

[Read in English](README.md)

Selector de emojis rápido y persistente para Wayland, inspirado en los paneles
por categorías de Windows, Android e iOS. Utiliza la base de datos de Rofimoji,
pero dibuja una interfaz GTK propia en vez de abrir Rofi.

## Características

- Barra superior fija con categorías e iconos monocromos de Nerd Font.
- Más de 1.900 emojis en una única vista de desplazamiento continuo.
- La categoría activa y su nombre siguen la posición del scroll.
- Los iconos superiores permiten saltar directamente a cada sección.
- Al pulsar un emoji, se escribe en la aplicación que tenía el foco.
- Mantiene el foco del teclado y la barra de escritura en la aplicación original.
- Permite insertar varios emojis seguidos; el mismo atajo muestra u oculta el
  selector.
- Modo residente opcional: GTK y los emojis se construyen una sola vez para que
  las siguientes aperturas sean prácticamente instantáneas.
- Interfaz automática en español e inglés.
- Estética oscura pensada para integrarse en escritorios Wayland.

## Cómo funciona

`emoji-picker` es la aplicación GTK. En modo residente permanece oculta en
segundo plano con la interfaz precargada. `emoji-picker-show` es un cliente de
shell diminuto que envía la orden `toggle` mediante un socket Unix. Si el proceso
residente no existe, el cliente lo inicia automáticamente.

Rofimoji no se ejecuta. El selector lee los CSV distribuidos por Rofimoji, que
sigue siendo una dependencia de datos. Se detectan instalaciones del sistema,
locales, mediante `pip` y mediante `pipx` en las rutas habituales de Linux.

## Compatibilidad

La aplicación necesita Wayland y un compositor compatible con el protocolo
Layer Shell. Debería funcionar con:

- Hyprland
- Sway y otros compositores basados en wlroots, como River, Wayfire y labwc
- Niri
- KDE Plasma sobre Wayland
- Compositores basados en Mir cuando `zwlr_layer_shell_v1` esté habilitado

Actualmente **no** funciona en GNOME sobre Wayland ni en escritorios X11 porque
GTK Layer Shell no puede operar en ellos. Consulta las
[notas de compatibilidad de GTK Layer Shell](https://github.com/wmww/gtk-layer-shell#supported-desktops).

## Dependencias

- Python 3
- GTK 3 y PyGObject/GObject Introspection
- GTK Layer Shell con datos de introspección para Python
- [Rofimoji](https://github.com/fdw/rofimoji), usado como base de datos
- `wtype`, para escribir en la aplicación Wayland anterior
- `nc` o `ncat` con soporte para sockets Unix
- JetBrainsMono Nerd Font
- Noto Color Emoji

### Arch Linux

```bash
sudo pacman -S --needed python python-gobject gtk3 gtk-layer-shell \
  rofimoji wtype openbsd-netcat ttf-jetbrains-mono-nerd noto-fonts-emoji
```

### Debian y Ubuntu

Los nombres pueden variar ligeramente entre versiones:

```bash
sudo apt update
sudo apt install python3 python3-gi gir1.2-gtk-3.0 \
  gir1.2-gtk-layer-shell-0.1 wtype netcat-openbsd \
  fonts-noto-color-emoji pipx
pipx install rofimoji
```

Instala JetBrains Mono desde las
[versiones oficiales de Nerd Fonts](https://github.com/ryanoasis/nerd-fonts/releases)
si tu distribución no ofrece el paquete parcheado.

### Fedora

```bash
sudo dnf install python3 python3-gobject gtk3 gtk-layer-shell \
  wtype nmap-ncat google-noto-emoji-color-fonts pipx
pipx install rofimoji
```

También puede ser necesario instalar JetBrainsMono Nerd Font manualmente.

### Otras distribuciones

Instala las dependencias anteriores mediante tu gestor de paquetes y Rofimoji
mediante el propio gestor o con:

```bash
pipx install rofimoji
```

Si los datos están en una ubicación poco habitual, indica la carpeta que
contiene los CSV de categorías:

```bash
export ROFIMOJI_DATA_DIR=/ruta/a/rofimoji/data
```

## Instalación

```bash
git clone https://github.com/alexbuzon10/Selector-de-emojis-para-Rofi.git
cd Selector-de-emojis-para-Rofi
install -Dm755 emoji-picker "$HOME/.local/bin/emoji-picker"
install -Dm755 emoji-picker-show "$HOME/.local/bin/emoji-picker-show"
```

Comprueba que `$HOME/.local/bin` esté en tu `PATH` o utiliza las rutas absolutas
de los ejemplos siguientes.

## Configuración del compositor

Lo recomendado es iniciar el proceso residente una vez por sesión gráfica y
asignar un atajo a `emoji-picker-show`.

### Hyprland

En `~/.config/hypr/hyprland.conf`:

```ini
exec-once = $HOME/.local/bin/emoji-picker --daemon
bind = SUPER, period, exec, $HOME/.local/bin/emoji-picker-show
```

Para una configuración Lua:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd(os.getenv("HOME") .. "/.local/bin/emoji-picker --daemon")
end)

hl.bind("SUPER + period", hl.dsp.exec_cmd(
    os.getenv("HOME") .. "/.local/bin/emoji-picker-show"
))
```

Recarga con `hyprctl reload`.

### Sway

En `~/.config/sway/config`:

```ini
exec $HOME/.local/bin/emoji-picker --daemon
bindsym $mod+period exec $HOME/.local/bin/emoji-picker-show
```

Recarga con `swaymsg reload`.

### Niri

Añade el inicio en el nivel principal de `~/.config/niri/config.kdl` y la tecla
dentro de su bloque `binds` existente:

```kdl
spawn-at-startup "~/.local/bin/emoji-picker" "--daemon"

binds {
    Mod+Period { spawn "~/.local/bin/emoji-picker-show"; }
}
```

Integra la entrada en tu bloque `binds`; no crees un segundo bloque duplicado.

### KDE Plasma sobre Wayland

1. Abre **Preferencias del sistema → Arranque automático** y añade
   `$HOME/.local/bin/emoji-picker --daemon` como orden al iniciar sesión.
2. En **Preferencias del sistema → Teclado → Atajos**, crea un atajo de orden
   para `$HOME/.local/bin/emoji-picker-show` y asigna la combinación deseada.

Los nombres exactos de los menús pueden variar entre versiones de Plasma.

### Otros compositores compatibles

Ejecuta una vez al comenzar la sesión gráfica:

```bash
$HOME/.local/bin/emoji-picker --daemon
```

Asigna el atajo deseado a:

```bash
$HOME/.local/bin/emoji-picker-show
```

Consulta la documentación del compositor para su sintaxis de autostart y
atajos. El cliente funciona sin autostart, pero la primera apertura será más
lenta porque tendrá que construir la interfaz.

## Uso

- Desplázate con la rueda o el panel táctil para recorrer la colección completa.
- Pulsa un icono superior para saltar a su categoría.
- Pulsa un emoji para escribirlo en la aplicación anterior.
- Sigue seleccionando para insertar varios emojis.
- Pulsa de nuevo el atajo configurado para ocultar el panel.
- Las teclas, incluido `Esc`, siguen llegando a la aplicación original porque
  el selector no toma el foco del teclado.

## Idioma

La interfaz sigue `LANG`: las configuraciones regionales españolas usan
español y las demás usan inglés. Puedes forzarlo al iniciar el proceso:

```bash
EMOJI_PICKER_LANGUAGE=es emoji-picker --daemon
EMOJI_PICKER_LANGUAGE=en emoji-picker --daemon
```

## Rendimiento

El modo residente intercambia una pequeña cantidad de memoria por aperturas muy
rápidas. En el equipo original, el proceso oculto utilizó unos 47 MiB de memoria
privada y 0 % de CPU en reposo. El valor depende de GTK, las fuentes y la
cantidad de emojis.

## Personalización

La constante `CSS`, al principio de `emoji-picker`, controla colores, fuentes,
espaciado, dimensiones y estados. `CATEGORIES` controla iconos, nombres y los
archivos de datos de Rofimoji.

Después de editar el script instalado, reinicia el proceso residente:

```bash
pkill -f '/emoji-picker --daemon'
$HOME/.local/bin/emoji-picker --daemon &
```

## Solución de problemas

### No aparecen emojis o faltan los datos de Rofimoji

Comprueba la instalación de Rofimoji y utiliza `ROFIMOJI_DATA_DIR` si es
necesario. La carpeta debe contener archivos como
`emojis_smileys_emotion.csv`.

### Los iconos de categorías son cuadrados

Instala una versión actual de JetBrainsMono Nerd Font y actualiza la caché con
`fc-cache -f`.

### Los emojis son monocromos o no aparecen

Instala Noto Color Emoji y reinicia la aplicación GTK.

### El atajo no hace nada

Ejecuta ambos componentes desde un terminal y revisa la salida:

```bash
$HOME/.local/bin/emoji-picker --daemon
$HOME/.local/bin/emoji-picker-show
```

Comprueba también las herramientas y el socket:

```bash
command -v nc || command -v ncat
command -v wtype
ls "${XDG_RUNTIME_DIR:-/tmp}/emoji-picker.sock"
```

### La ventana nunca aparece

Confirma que la sesión sea Wayland y que el compositor admita Layer Shell.
GNOME Wayland y X11 no son compatibles con la implementación actual.
