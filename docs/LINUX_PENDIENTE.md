# Linux: ñ, tildes y caracteres no ASCII (versión egui) — pendiente de probar

Solo se usa la versión egui (`native/`), en Windows y en Linux. Tauri ya no cuenta.

## Síntoma
En Kubuntu, dentro de Scratchpad no se puede escribir la ñ ni algunos caracteres no ASCII; en otras apps
sí, y no salen cuadritos (no es la fuente). En Windows funciona bien.

## Causa (leída en el código de las librerías, 2026-12-06)
- Cuando el editor tiene el foco, egui le pide IME a la ventana (`set_ime_allowed(true)`).
- Con IME permitido, winit 0.30 en X11 pasa las teclas por XIM/ibus/fcitx y entrega los caracteres
  compuestos o no ASCII como `WindowEvent::Ime(Commit("ñ"))` (`winit/.../x11/event_processor.rs`).
- egui-winit 0.29.1 **ignora todos los eventos IME en Linux** (`egui-winit/src/lib.rs:331`,
  https://github.com/emilk/egui/issues/5008) → la ñ se pierde. Las letras ASCII llegan por
  `KeyboardInput` y por eso sí funcionan.

## Arreglo (commit con este archivo)
`linux_no_ime()` en `native/src/main.rs`: en Linux borra la petición de IME en cada frame. Sin IME, winit
compone con xkb (teclas muertas y Compose incluidas) y manda el carácter como texto normal.
En Windows no cambia nada.

Variables para probar:
- `SCRATCHPAD_IME=1` → comportamiento anterior (con IME), para comparar.
- `SCRATCHPAD_DEBUG_KEYS=1` → imprime en la terminal lo que llega: `texto "ñ"`, `ime Commit(...)`, `tecla ...`.

## Prueba directa en el Kubuntu
```bash
cd ~/…/scratchpad && git pull
cd native && cargo build --release        # si falta algo: sudo apt install libxkbcommon-dev libgtk-3-dev
SCRATCHPAD_DEBUG_KEYS=1 ./target/release/scratchpad   # con el Scratchpad instalado cerrado
```
Escribir: `ñ Ñ á é í ó ú ü ¿ ¡ — “comillas” … € °`

| Resultado | Qué significa |
|---|---|
| Todo se escribe y la terminal muestra `texto "ñ"` | Arreglado → instalar el binario donde esté el lanzador actual |
| No se escribe y la terminal no muestra **nada** al pulsar ñ | La tecla no llega ni como texto: revisar `setxkbmap -query` y `echo $XMODIFIERS $GTK_IM_MODULE` |
| Solo con `SCRATCHPAD_IME=1` aparece `ime Commit("ñ")` y no se escribe | Confirma la causa (comparación) |
| Funciona la ñ pero no las tildes con tecla muerta | Falta la tabla Compose de xkb (`ls /usr/share/X11/locale/*/Compose`) o el locale no es UTF-8 (`locale`) |

Plan B si no basta: subir eframe/egui a una versión en la que egui-winit ya procese el IME en Linux
(hay cambios de API desde 0.29: `FontData`, `Frame::none`…).

## Otros detalles de Linux (no urgentes)
- `setup_fonts` solo carga fuentes de `%WINDIR%\Fonts`; en Linux usa las que trae egui. Hoy no
  salen cuadritos, pero si algún símbolo sale como ☐, cargar DejaVu/Noto de `/usr/share/fonts`.
- Datos en Linux: `~/.local/share/scratchpad` (session.json, history/).
