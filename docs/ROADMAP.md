# Roadmap de Atoll

Fuente de verdad del backlog: los demás chats la leen desde el repo. Cada ítem es un PR separado
(rama -> PR -> 3 checks -> Squash and merge). Los cambios de arquitectura o dependencias actualizan
`docs/ARCHITECTURE.md` y `docs/DEPENDENCIES.md` en el mismo PR.

Las ideas todavía sin decidir viven en `docs/IDEAS.md`, no acá.

## Reglas innegociables

1. **Recursos:** < 20 MB de RAM y 0 % de CPU en reposo. Loop 100 % orientado a eventos, sin render loop.
   Solo cuatro timers permitidos: (a) animación efímera, (b) reloj de un disparo por minuto (ítem 9),
   (c) debounce de 50 ms al recargar `config.ini` (ítem 11) y (d) retardo de hover de un disparo de hasta
   2000 ms al entrar el mouse cuando `hover_delay_ms > 0` (ítem 12a).
2. **Core en Rust puro.** Sin webview ni frameworks de UI. Cada crate nuevo se justifica en
   `docs/DEPENDENCIES.md`, en el mismo PR que lo agrega.
3. **Monorepo:** `core/`, `packages/`, `plugins/`, `docs/`, `.github/`.
4. **Integraciones** (Git, IA, N8N, Office, avatar, música, dock) solo como plugins en `plugins/`:
   procesos separados con IPC local. Sin plugins, el Core no carga nada extra. Los plugins no abren
   ventanas propias: mandan un árbol de widgets y el Core lo dibuja.
5. **Open source (Apache-2.0):** sin `unwrap`/`expect`/`panic` en producción, clippy y fmt limpios,
   docs en los `pub` items, sin dependencias GPL/AGPL.

## Estado

Referencia: Hecho / En revisión / Pendiente.

| # | Ítem | Estado |
|---|---|---|
| 1 | Estructura inicial del monorepo, README y `CLAUDE.md` | Hecho |
| 2 | Licencia Apache-2.0, política de marca (`TRADEMARK.md`) y CI en ubuntu, windows y macos | Hecho |
| 3 | Workspace de Cargo con los 5 crates base y docs de arquitectura | Hecho |
| 4 | Ventana de la isla en Windows con loop orientado a eventos (#1) | Hecho |
| 5 | Render con `tiny-skia` y transparencia por píxel (#2) | Hecho |
| 6 | Protección de `main`: PR obligatorio y los 3 checks requeridos | Hecho |
| 7 | Animación de hover: la isla pasa de 400x40 a 480x64 y vuelve, con timer efímero (#3) | Hecho |
| 8 | Primitiva de texto en `atoll-render` (#5) | Hecho |
| 9 | Reloj en la isla (#6) | Hecho |
| 10 | Escalado DPI por monitor (#7) | Hecho |
| 11 | Archivo de configuración y temas (colores, tamaños, radio, opacidad, margen) (#11, #12) | Hecho |
| 12a | Comportamiento configurable (`hover_delay_ms`, `animation_ms`, `style = island \| notch`) (#13) | Hecho |
| 13 | Release v0.1: workflow de release con ejecutable de Windows y README | Hecho |
| 12b | Ocultarse hasta el borde (ex autoocultar) | Pendiente (más adelante) |
| 14a | `atoll-ui`: árbol de widgets, validación y motor de layout puro | Hecho |
| 14b | `atoll-ui`: hit-testing, estado de interacción y ruteo de eventos | Hecho |
| 14c | `atoll-ui`: pintado con `atoll-render`, íconos vectoriales y `ThemePalette` | Hecho |
| 14d | `atoll-ui`: eventos de mouse en Windows e integración del reloj en la isla | Hecho |
| 15 | Protocolo IPC y host de plugins (con árbol de widgets), v0.3 | Pendiente |
| 16 | Idiomas es/en, v0.3 | Pendiente |
| 17 | `atoll-settings`, menú de configuración (ejecutable aparte), v0.4 | Pendiente |
| 18 | Plugin de música (Windows primero), v0.6 | Pendiente |
| 19 | Backend de Linux (Wayland primero), v2.0 | Pendiente |
| 20 | Backend de macOS, v2.0 | Pendiente |
| 21 | Dock propio (plugin, solo Windows), opcional para v1.0 | Pendiente |

**v0.1.0 (publicada) = ítems 8 a 13 (con 12a, sin 12b), solo Windows. v0.2.0 (publicada) = ítem 14 (`atoll-ui`) y su integración en la isla.** **v1.0 = versión completa para Windows; Linux y macOS son v2.0** (ver `Rumbo hacia v1.0`). Linux y macOS no se prometen hasta que existan.

## Mediciones de referencia

- Las mediciones oficiales por versión están en la sección `Medición` del `README.md`: `WorkingSet64` y la memoria del Administrador de Tareas se informan por separado (ver `docs/HANDOFF.md`).
- Referencia histórica: Windows, build debug, isla abierta en reposo: 7,0 MB de RAM y 0,00 de CPU (hasta el ítem 5).
- Cada PR que toque render, ventana o timers tiene que volver a medir y reportar RAM y CPU en reposo.

## Ítems recientes completados

### 8. Primitiva de texto en `atoll-render` (hecho)

- Solo `atoll-render`: no toca la ventana ni el backend.
- `TextRenderer::draw` dibuja un texto sobre un `Frame`; `measure` y `line_metrics` ayudan a centrarlo.
- Dependencia: `fontdue` (`0.9`, `default-features = false`). Fuente Inter Medium recortada, embebida con
  `include_bytes!` (`docs/FONTS.md`, `THIRD_PARTY_NOTICES.md`).
- Caché de glifos acotada (512 entradas): lo que no cambia no se rasteriza de nuevo.
- **Aceptación:** tests de píxeles (cobertura, color, recorte, caché), fmt, clippy y tests en verde en los 3 SO,
  RAM en reposo en Windows <= 8 MB.

### 9. Reloj en la isla (hecho)

- La hora local sale de `GetLocalTime` (Windows). Sin crates de fechas.
- El backend recibe un `Painter` (trait en `atoll-platform`) y el Core pinta el contenido (`IslandPainter`).
- En reposo la isla muestra `HH:MM`; con hover muestra la hora y la fecha (`sáb 7 nov`).
- **Excepción deliberada a la regla de timers:** UN timer de un solo disparo por minuto, alineado al cambio de
  minuto. Se calcula cuántos milisegundos faltan (+ 20 ms de margen) y se re-arma en cada disparo. Sin polling.
  Solo se redibuja si el minuto cambió. Documentado en `docs/ARCHITECTURE.md`.
- Se re-arma el timer también ante `WM_TIMECHANGE` y al volver de suspensión (`WM_POWERBROADCAST`), para no
  quedar desfasado.
- La animación de hover sigue funcionando con el texto adentro.
- **Aceptación:** CPU en reposo 0,00 medido; la hora cambia exactamente al minuto; RAM <= 8 MB.

### 10. Escalado DPI por monitor (hecho)

- Las medidas de `IslandConfig` pasan a ser **lógicas** (96 DPI). El backend las multiplica por el factor de
  escala del monitor (`atoll_platform::dpi`), y el `Painter` recibe el tamaño físico y la escala.
- Per-Monitor-V2 (`SetProcessDpiAwarenessContext`, con respaldo a `SetProcessDPIAware` en Windows anteriores a
  1703): `WM_DPICHANGED` y `WM_DISPLAYCHANGE` recalculan tamaños físicos, margen y animador
  (`Animator::resize`, sin animar, conservando el hover) y redibujan una sola vez. Se invalida la caché de
  glifos (`TextRenderer::clear_cache`) cuando cambia la escala.
- **Aceptación:** misma isla, mismo tamaño físico y nítida con 100, 125, 150 y 200 % de escala y en dos monitores
  con DPI distinto; cambiar el escalado en Configuración reacomoda la isla sin reiniciar; sin render loop ni
  timers nuevos; CPU en reposo 0,00.

### 11. Archivo de configuración y temas (hecho)

- Configuración con formato propio mínimo (`clave = valor` por secciones en `packages/atoll-config`, parser y
  serializador propios con tests), sin `serde` ni `toml`. Ubicación en Windows: `%APPDATA%\Atoll\config.ini`.
- Valores inválidos no rompen nada: se usa el valor por defecto y se informa por `stderr` (sin repetir advertencias
  idénticas al recargar). Si solo se define `width` o `height` mayor al `hover_*` por defecto, se ajusta el hover
  automáticamente con advertencia.
- Permite configurar tema (`black`, `graphite`, `white`), colores (`background`, `text_color`), tamaños,
  radio de borde (`auto` o píxeles), opacidad (`0..=100`, con alfa premultiplicado) y margen superior.
- Recarga en vivo al detectar cambios sobre `%APPDATA%\Atoll\config.ini` con `ReadDirectoryChangesW` (hilo
  auxiliar bloqueado en el SO, 0% CPU en reposo) y debounce de un disparo de 50 ms.

### 12a. Comportamiento configurable (hecho)

- Sección `[behavior]` en `config.ini` con recarga en vivo:
  - `hover_delay_ms` (`0..=2000`, por defecto `0`): retardo antes de expandir al entrar el mouse, implementado
    con una máquina de estados portable (`HoverAction`) y un timer de un solo disparo (`HOVER_DELAY_TIMER`) que
    se cancela (`KillTimer`) si el mouse sale antes de que venza. La salida contrae siempre sin retardo.
  - `animation_ms` (`0..=1000`, por defecto `180`): duración de expandir y contraer (`0` = instantáneo).
  - `style` (`island | notch`, por defecto `island`): en `notch` la ventana se ubica en `y = 0` ignorando
    `top_margin`, con esquinas superiores rectas y esquinas inferiores redondeadas (`CornerRadii`).

### 13. Release v0.1 (hecho)

- Workflow `.github/workflows/release.yml` para `windows-latest` con disparo por tag `v*.*.*` y corrida manual
  `workflow_dispatch` (solo artifact), verificando versión contra `Cargo.toml`, extrayendo notas desde `CHANGELOG.md`,
  empaquetando `atoll-vX.Y.Z-windows-x64.zip` (`atoll.exe`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `LEEME.txt`) y su
  `.sha256`, y publicando con `gh release create` sin sobrescribir releases existentes.
- `CHANGELOG.md`, `docs/RELEASING.md` y `README.md` actualizados para `v0.1.0` (solo Windows).

### 14a. `atoll-ui`: árbol de widgets y motor de layout puro (hecho)

- Crate `packages/atoll-ui` sin dependencias externas ni internas: tipos enteros propios (`Size`, `Rect`, `Rgba`),
  `Node`, `WidgetKind` (`Row`, `Column`, `Box`, `Spacer`, `Divider`, `Label`, `Icon`, `ProgressBar`, `Button`,
  `IconButton`, `Toggle`, `Slider`), `WidgetId`, `Permille`, `IconId` (`#[non_exhaustive]`), `Edges`, `Length`
  (`Auto`, `Fixed`, `Fill`), `MainAlign`, `CrossAlign` y trait `TextMeasurer`.
- Validación explícita `validate_tree` (sin panics) con límites de profundidad (`32`), cantidad de nodos (`1024`),
  unicidad de `WidgetId` no cero y validación de rangos (`Permille <= 1000`, dimensiones lógicas `<= 4096`).
- Motor de layout puro y determinista (`compute_layout`) con aritmética saturante: ningún hijo desborda jamás el
  `content_rect` de su padre, probado con tests unitarios y de invariantes sobre árboles generados por PRNG en Linux.

### 14b. `atoll-ui`: hit-testing, estado interactivo y ruteo de eventos (hecho)

- Hit-testing puro (`hit_test`): detecta widgets interactivos habilitados (`Button`, `IconButton`, `Toggle`, `Slider`),
  respetando bordes `[x, x + w) × [y, y + h)`, solapamiento (gana el último hijo) y recorte por `content_rect` de los
  ancestros.
- Estado interactivo por `WidgetId` (`UiState::handle` y `UiState::sync`) sin mutar el árbol: captura de clic en
  `Button`/`IconButton`/`Toggle` al salir y volver a entrar, arrastre continuo en `Slider` acotado a `0..=1000` permille
  sin división por cero, ignorado de botones no izquierdos y rueda, y cálculo exacto de `needs_redraw`.

### 14c. `atoll-ui`: pintado con `atoll-render`, íconos vectoriales y `ThemePalette` (hecho)

- `atoll-ui` depende únicamente de los crates internos `atoll-config` y `atoll-render` (0 dependencias externas;
  `atoll-render` sigue siendo el único crate que conoce `tiny-skia`).
- `atoll-render` expone `ClipRect`, `PathCmd` (`MoveTo`, `LineTo`, `QuadTo`, `CubicTo`, `Close` en grilla entera `24x24`),
  `fill_rounded_rect`, `stroke_path` y `TextRenderer::draw_clipped` con recorte estricto y aritmética saturante.
- Catálogo de los 11 `IconId` como datos planos (`&'static [PathCmd]`) más marcador neutro (`IconId::Unknown`) sin error
  ni pánico; `ThemePalette::from_appearance(&AppearanceSection)` con derivación entera de estados y acento por preset;
  `TextMeasurer` implementado para `atoll_render::TextRenderer`; `paint_tree` / `paint_tree_with_text` y galería visual
  en `packages/atoll-ui/examples/gallery.rs`.

### 14d. `atoll-ui`: eventos de mouse en Windows e integración en la isla (hecho)

- `atoll-platform` (sin depender de `atoll-ui`) expone `MouseButton`, `PointerEvent` (`Move`, `Leave`, `Down`, `Up` en
  coordenadas físicas), `PainterAction` (`OpenConfig`, `Quit`), `PointerOutcome`, `Animator::is_fully_expanded` y los
  métodos `Painter::set_expanded`, `Painter::on_pointer` y `Painter::open_config`.
- El backend de Windows rutea `WM_MOUSEMOVE`, `WM_MOUSELEAVE`, `WM_LBUTTONDOWN` (con `SetCapture`), `WM_LBUTTONUP` (con
  `ReleaseCapture`) y `WM_CAPTURECHANGED`, redibujando una sola vez únicamente cuando `needs_redraw == true`. El clic
  derecho (`WM_RBUTTONUP`) sigue cerrando la isla. Cero timers nuevos.
- En reposo y durante toda la animación de expansión o contracción se dibuja solo la hora centrada; con la isla en hover y
  la expansión terminada (`is_fully_expanded`), `atoll-core` dibuja un árbol de `atoll-ui` con la hora y la fecha a la
  izquierda y los `IconButton` de Ajustes (que abre `%APPDATA%\Atoll\config.ini` con `explorer.exe`) y Cerrar a la derecha,
  adaptándose al estilo (`island` / `notch`), radio de esquina, tema y DPI (`UiState::sync`).

## Rumbo hacia v1.0

**v1.0 = versión completa para Windows; Linux y macOS son v2.0.** Los textos públicos (README, Releases,
panel About de GitHub, redes) no prometen Linux ni macOS hasta que existan. Las etapas están ordenadas por
prioridad, sin fechas ni compromisos de calendario. Las ideas que todavía no son trabajo concreto viven en
`docs/IDEAS.md`.

### Publicada: v0.2.0

Incluye `atoll-ui` (ítems 14a a 14d), la isla expandida con hora, fecha y botones de Ajustes y Cerrar,
la fuente ampliada, los archivos de comunidad y el endurecimiento del lanzamiento del botón Ajustes.
Detalle en `CHANGELOG.md`.

### v0.3

1. **Spike de viabilidad de Atoll Guard** (fuera del repo). Su resultado condiciona el diseño del ítem 15,
   por eso va primero. Qué fuente de datos usar, si se puede observar por eventos y qué cobertura real tiene
   quedan por verificar en el spike; este documento no asume ninguna respuesta.
2. **15. Protocolo IPC y host de plugins** (con árbol de widgets). Incluye:
   - Tubería local restringida al mismo usuario (ver "Deuda y seguimiento" (d)).
   - Test que falle si el formato del protocolo cambia sin subir `PROTOCOL_VERSION`, y mensaje claro cuando un
     plugin necesita una versión más nueva (ver (c)).
   - Soporte para plugins que escuchan eventos del sistema (sin polling).
   - Protocolo en `atoll-ipc`, SDK en `atoll-plugin-sdk`, host en `atoll-core`. Named pipes en Windows. Los
     plugins mandan un árbol de widgets y el Core lo dibuja.
   - Manifiesto de plugin con el mismo formato propio de configuración (sin agregar parser de TOML).
   - Un ADR en `docs/` fija transporte, framing, versionado y permisos antes de escribir código.
   - Antes del primer plugin oficial hay que agregar `exclude = ["plugins"]` al `Cargo.toml` raíz y actualizar
     el `.gitignore` (quitar `/plugins/*` y `!plugins/.gitkeep`, e ignorar `/plugins/**/target/`).
   - **Aceptación:** un plugin de ejemplo pinta contenido en la isla; con 0 plugins la RAM no cambia.
3. **16. Idiomas es/en.** Tablas embebidas para español e inglés, sin crates de i18n.
4. **Plugin Atoll Guard** (indicadores de micrófono, cámara y ubicación). Se activa con una sección `[plugins]`
   en `config.ini` hasta que exista `atoll-settings`. Ficha en `docs/IDEAS.md`.
5. **Después de publicar la v0.3: intentar publicar en winget.** Verificar que el instalador tipo zip con
   ejecutable portable es aceptado y si la validación rechaza binarios sin firmar. Si rechaza, registrar que
   hay que reevaluar la firma de código.

### v0.4

- **17. `atoll-settings`, menú de configuración.** Ejecutable separado (`core/atoll-settings`) construido con
  `atoll-ui`. Escribe el archivo de configuración y se cierra, de modo que cuando está cerrado no consume RAM.
- **Ícono en la bandeja del sistema:** reabrir, ajustes y salir.
- **Iniciar con Windows:** solo si el usuario lo activa, escribiendo la clave `Run` del usuario actual (nunca
  por defecto ni para todos los usuarios).

### v0.5

- **Monitoreo de agentes de IA:** plugin alimentado por un comando local `atoll-notify`, sin claves ni nube.
- **Elegir monitor:** en cuál vive la isla (hoy solo el principal).
- **Ocultarse con aplicaciones en pantalla completa.**

### v0.6

- **18. Música (Windows primero):** primer plugin de media. Usa las APIs de medios de Windows fuera del Core
  para no ensuciar su binario ni su consumo base.
- **Temporizador de foco.**

### v0.7

- **Integración con grandMA2 y grandMA3** (nicho). Verificar el protocolo con la documentación de MA
  Lighting antes de diseñar.
- **Bandeja de archivos.**

### v1.0

- Firma de código, si se consigue.
- MSIX y Microsoft Store. Antes hay que verificar que `%APPDATA%\Atoll\config.ini` sigue funcionando dentro de
  un paquete MSIX (ver "Deuda y seguimiento" (e)).
- Pulido y documentación.
- **21. Dock propio** (plugin, solo Windows, sin reemplazar la bandeja del sistema): opcional.

### Más adelante o fuera del proyecto

- Conexión desde el celular (después de v1.0).
- Historial del portapapeles (requiere decisiones de privacidad antes de implementar: qué se guarda, durante
  cuánto tiempo y qué aplicaciones se excluyen; los portapapeles suelen contener contraseñas).
- Ocultarse hasta el borde (el ex 12b, autoocultar): mostrar la isla al acercar el puntero al borde superior.
- Protección OLED por desplazamiento de píxeles (ver "Deuda y seguimiento" (f)).
- **v2.0:** **19. Backend de Linux** (Wayland primero; X11 queda fuera; ADR de la dependencia antes de código) y
  **20. Backend de macOS** (panel sin bordes, flotante, sin ícono en el Dock). Criterio de aceptación de ambos:
  isla visible y 0 % de CPU en reposo medido.
- Navegador propio: descartado de Atoll (proyecto aparte).

## Deuda y seguimiento

Pendientes registrados, sin prioridad ni fecha asignada salvo donde se indica el ítem al que pertenecen.

- **(a) README, memoria del Administrador de Tareas:** completar la columna "Memoria según el Administrador de
  Tareas" de v0.1.0 y v0.2.0 (hoy figura "no medido").
- **(b) Memoria al expandir:** investigar por qué la isla expandida usa unos 2 MB más que la contraída y si esa
  memoria se devuelve al contraer.
- **(c) Versionado del protocolo IPC (ítem 15):** test que falle si el formato del protocolo cambia sin subir
  `PROTOCOL_VERSION`, y mensaje claro cuando un plugin necesita una versión más nueva del protocolo.
- **(d) Seguridad de la tubería local del IPC (ítem 15):** debe restringir quién puede conectarse (solo el mismo
  usuario).
- **(e) Microsoft Store (v1.0):** antes de publicar, verificar que `%APPDATA%\Atoll\config.ini` sigue
  funcionando, porque los paquetes MSIX redirigen las escrituras de AppData.
- **(f) Idea de baja prioridad, pantallas OLED:** desplazar la isla 1 o 2 píxeles en cada redibujado por minuto
  para proteger pantallas OLED, sin agregar timers.
