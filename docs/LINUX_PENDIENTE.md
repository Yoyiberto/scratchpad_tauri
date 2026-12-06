# Linux: ñ, acentos y caracteres "raros" (pendiente de probar)

Estado al 2026-12-06, revisado desde Windows (el Kubuntu no respondía por SSH):

- En Windows **no hay ningún arreglo de la ñ sin subir**: `main` = `origin/main` (53a3b73) y el código
  no tiene nada específico de ñ/UTF-8. En Windows funciona porque Windows entrega la ñ y los acentos ya
  compuestos, y la versión egui carga fuentes de Windows con muchos símbolos.
- El Linux probablemente sigue en la versión **Tauri** de antes del port egui (commit ≤ ca5d208).
  Hacer `git pull` trae el port egui (`native/`), pero **no arregla nada de teclado en Tauri**.

## 1. Primero: ¿qué versión corre en Linux?

```bash
cd ~/…/scratchpad && git log --oneline -3 && git pull
which scratchpad; ps aux | grep -i scratchpad
echo $XDG_SESSION_TYPE $GTK_IM_MODULE $QT_IM_MODULE $XMODIFIERS
setxkbmap -query            # distribución: es, latam o us intl (dead keys)
```

## 2. Prueba directa (2 minutos)

Escribir en el scratchpad, y en otra app (Kate y algún programa GTK, p. ej. `zenity --entry`):

```
ñ Ñ á é í ó ú ü ¿ ¡ — “comillas” … → ≥ ✓ € °
```

| Qué pasa | Causa probable | Arreglo |
|---|---|---|
| ñ/á **no entran** en scratchpad **ni** en otras apps GTK | Falta el módulo de entrada de GTK en KDE (las teclas muertas y el compose no se procesan) | `GTK_IM_MODULE=ibus` (o `fcitx`, o `xim`) en `~/.config/environment.d/im.conf` y volver a iniciar sesión |
| Entran en Kate/GTK pero **no** en scratchpad Tauri | WebKitGTK no ve el IM | lanzar con `GTK_IM_MODULE=xim scratchpad` para probar; si funciona, ponerlo en el `.desktop` |
| Entran pero salen como **cuadritos** (☐) | Falta la fuente (sobre todo en la versión egui, ver §3) | ver §3 |
| **No abre** un archivo `.txt` con ñ | El archivo está en Windows-1252/Latin-1, no en UTF-8; las dos versiones usan `read_to_string` y lo rechazan | `iconv -f WINDOWS-1252 -t UTF-8` o modificación §4 |

## 3. Si se usa la versión egui (`native/`) en Linux

`setup_fonts` en `native/src/main.rs` solo busca fuentes en `%WINDIR%\Fonts`. En Linux no encuentra
ninguna y se queda con las fuentes que trae egui por defecto: la ñ y los acentos sí están, pero los
símbolos (`→ ≥ ✓ “ ” …`) pueden salir como cuadritos. Modificación propuesta (sin probar):

```rust
// en setup_fonts, además de las de Windows:
for (name, path, fam) in [
    ("dejavu",   "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",     FontFamily::Proportional),
    ("dejavu-m", "/usr/share/fonts/truetype/dejavu/DejaVuSansMono.ttf", FontFamily::Monospace),
    ("noto-sym", "/usr/share/fonts/truetype/noto/NotoSansSymbols2-Regular.ttf", FontFamily::Proportional),
] { /* fs::read(path) → font_data + families[fam].push(name) */ }
```

Teclas muertas (´ + a → á) en egui/winit dependen del IME: si en Linux la ñ entra pero los acentos
no, probar con `GTK_IM_MODULE`/`XMODIFIERS=@im=ibus` y, si sigue fallando, es un tema de winit (no del
código de la app).

Compilar en Linux: `cd native && cargo build --release` (hace falta `libxkbcommon-dev`,
`libgtk-3-dev` para `rfd`). Ojo: en Linux egui guarda en `~/.local/share/scratchpad`, pero Tauri
usa `app_local_data_dir()` (`~/.local/share/<identificador de tauri.conf.json>`), así que **no comparten
`session.json`** como en Windows: copiar la sesión a mano la primera vez.

## 4. Archivos que no son UTF-8 (las dos versiones, también en Windows)

Cambiar `fs::read_to_string` por leer bytes y, si no es UTF-8 válido, decodificar como Windows-1252
(o al menos `String::from_utf8_lossy`) en `src-tauri/src/lib.rs::read_text` y en
`native/src/main.rs` (abrir archivo). Prueba: `printf 'a\xf1o\n' > latin1.txt` y abrirlo → debe verse `año`.
