# Atoll — reglas para agentes de código

Fuente canónica de reglas. Leelas completas antes de tocar código. El contexto largo, las decisiones y su porqué están en `docs/HANDOFF.md`. El repo es la fuente de verdad: si algo de acá contradice el código, avisá antes de seguir.

## Producto
Atoll (repo `juanchiappa/atoll-ui`) es una UI liviana y nativa para Windows, Linux y macOS. Nació como isla dinámica y apunta a personalizar el SO. Core en Rust. Licencia Apache-2.0; el nombre y el logo están protegidos por `TRADEMARK.md`. Hoy funciona solo en Windows.

## Reglas innegociables
Si una tarea contradice alguna, PARÁ y avisá antes de escribir código.
1. Recursos: menos de 20 MB de RAM y 0% de CPU en reposo (medido: ~7 MB). Loop 100% orientado a eventos, sin render loop, sin polling.
2. Core en Rust puro. Sin webview, sin frameworks de UI (nada de winit, egui, Tauri, Electron). Ninguna dependencia nueva sin justificación escrita en `docs/DEPENDENCIES.md` Y aprobación del dueño.
3. Monorepo: `core/`, `packages/`, `plugins/`, `docs/`, `.github/`.
4. Integraciones (Git, IA, N8N, Office, avatar, música, dock) SOLO como plugins en `plugins/`: procesos separados con IPC local. Sin plugins, el Core no carga nada extra. Los plugins no abren ventanas propias: mandan un árbol de widgets y el Core lo dibuja.
5. Código listo para público: sin `unwrap`/`expect`/`panic!` en producción, clippy y fmt limpios, docs en todo `pub`, sin dependencias GPL/AGPL.

## Estructura
```
core/atoll-core        binario "atoll": loop de eventos, contenido (island), estado, host de plugins
core/atoll-platform    TODO el código específico de SO (cfg(target_os)); módulos portables animation, clock y dpi
core/atoll-render      render por software con tiny-skia; texto con fontdue y fuente embebida
packages/atoll-config  configuración y temas: parser y serializador propios sin dependencias
packages/atoll-ui      mini toolkit declarativo de widgets: árbol, layout, eventos, tema, íconos y pintado (solo deps internas atoll-config y atoll-render)
packages/atoll-ipc     protocolo IPC Core <-> plugins
packages/atoll-plugin-sdk
plugins/               plugins oficiales (cada uno, proyecto Cargo independiente)
docs/                  ARCHITECTURE.md, CONFIG.md, DEPENDENCIES.md, ROADMAP.md, HANDOFF.md, FONTS.md
```
Planeado: `core/atoll-settings` (menú de configuración, ejecutable aparte).

## Estado
Hecho (Windows): ventana de isla con alfa por píxel (`WS_EX_LAYERED` + `UpdateLayeredWindow`), render con tiny-skia (borde suavizado, color, opacidad y radio por esquina configurables), animación de hover con timer efímero y retardo opcional (`hover_delay_ms`, `animation_ms`), estilo `island` o `notch` (muesca superior), texto, reloj, escalado DPI por monitor, archivo de configuración y temas (`%APPDATA%\Atoll\config.ini`) con recarga en vivo, y el toolkit `atoll-ui` integrado en la isla expandida (hora, fecha y botones de Ajustes y Cerrar). Versiones publicadas: v0.1.0 y v0.2.0. Linux y macOS devuelven `Unsupported`.
Verificá el estado real leyendo `Cargo.toml` de cada crate, `docs/ROADMAP.md` y `docs/DEPENDENCIES.md`.

## Dependencias aprobadas
- `windows-sys` 0.59 (solo `cfg(windows)`, solo `atoll-platform`), con features mínimas.
- `tiny-skia` 0.11 con `default-features = false, features = ["std"]` (solo `atoll-render`).
- `fontdue` 0.9 con `default-features = false` (solo `atoll-render`): ver `docs/DEPENDENCIES.md`.
Cualquier otra está prohibida hasta que se apruebe.

## Convenciones de código
- Edición 2021, `rust-version = "1.88"`. `Cargo.lock` SE COMMITEA.
- Lints del workspace: `unwrap_used`, `expect_used`, `panic` en deny; `missing_docs` en warn. `clippy.toml` permite `unwrap`/`expect` solo en tests.
- `unsafe` solo en `atoll-platform`, en bloques mínimos, cada uno con comentario `// SAFETY:`.
- Código de SO solo en `atoll-platform`. La lógica que no depende del SO (estado, animaciones) va en módulos portables, con tests que corran en Linux.
- Errores con `Result` y tipos propios. `Box<dyn Error>` solo en `main`.
- Comentarios y docs en español; identificadores en inglés.
- Timers: solo cuatro permitidos. (a) El de animación, que existe únicamente mientras dura la animación. (b) Un timer de un solo disparo por minuto para el reloj, alineado al cambio de minuto. (c) Un timer de un solo disparo de 50 ms para el debounce al recargar `config.ini`. (d) Un timer de un solo disparo de hasta 2000 ms para el retardo de hover (`hover_delay_ms > 0`), que se arma al entrar el mouse y se cancela (`KillTimer`) si el mouse sale antes de que venza; con `hover_delay_ms = 0` no se arma. En reposo no queda ningún timer activo. Nada de polling ni `sleep` en hilos. Única excepción a "sin hilos extra": el hilo observador de configuración, que vive bloqueado en `ReadDirectoryChangesW` (0% CPU en reposo). Cualquier otro necesita aprobación y se documenta en `docs/ARCHITECTURE.md`.
- Se redibuja solo cuando algo cambió.

## Flujo de trabajo
1. Partí de `main` actualizado, en una rama: `feat/...`, `fix/...`, `docs/...`.
2. Un ítem del backlog por rama. Cambios atómicos.
3. Antes de dar algo por terminado, corré y pasá:
   - `cargo fmt --all --check`
   - `cargo clippy --workspace --all-targets -- -D warnings`
   - `cargo test --workspace`
   - Si tocaste la ventana o el backend de Windows: `cargo run` y probá a mano (hover, clic derecho para cerrar).
4. Commits convencionales en español: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
5. NUNCA hagas push a `main` ni force push. Dejá la rama commiteada y avisame: yo hago el push y el Pull Request. El CI corre en ubuntu, windows y macos; se mergea con Squash and merge.
6. Todo cambio de arquitectura o dependencias actualiza `docs/ARCHITECTURE.md` o `docs/DEPENDENCIES.md` en el mismo cambio.
7. Cierre de cada tarea: qué hiciste, qué verificaste (comandos y resultado) y qué NO pudiste verificar.

## Protegido
No modifiques `LICENSE` ni `TRADEMARK.md`. No toques `.github/workflows/` salvo que la tarea lo pida. Nunca commitees `target/`, binarios ni videos.

## Backlog (fuente: `docs/ROADMAP.md`)
Orden de prioridad, sin fechas. v0.3: spike de Guard (fuera del repo), 15 IPC y host de plugins, 16 Idiomas es/en, plugin Atoll Guard; después de publicar, intentar winget. v0.4: 17 `atoll-settings`, ícono en la bandeja, iniciar con Windows (opt-in). v0.5: monitoreo de agentes de IA (`atoll-notify`), elegir monitor, ocultarse con pantalla completa. v0.6: 18 música (Windows primero) y temporizador de foco. v0.7: grandMA2 y 3 y bandeja de archivos. v1.0: firma de código si se consigue, MSIX y Store, pulido; 21 dock opcional. Más adelante o fuera del proyecto: celular (después de v1.0), historial del portapapeles (requiere decisiones de privacidad), ocultarse hasta el borde (ex 12b), protección OLED, 19 backend de Linux y 20 de macOS (v2.0); navegador propio descartado.
v1.0 = versión completa para Windows; Linux y macOS son v2.0 y no se prometen en textos públicos hasta que existan. Ya publicadas: v0.1.0 (isla, reloj, DPI, configuración y temas, comportamiento 12a) y v0.2.0 (`atoll-ui` e isla expandida).

## Cómo hablarme
Español rioplatense, directo. Una sola recomendación, no menús de opciones. Archivos completos, no parches. Si algo es ambiguo, preguntá UNA vez antes de escribir código.
