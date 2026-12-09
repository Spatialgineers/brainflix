# BrainFlix - SGX.Story

## Qué hace esta app

BrainFlix es un reproductor de video estilo streaming con la identidad de Spatialgineers. Trae una cola (playlist) de videos MP4 propios del estudio, entre ellos "LIDER Tower Deployment", "Spatialgineers Manifesto", "Infinite Borikua Metaverse" y "Trippy Terpene Trails", cada uno con su subtítulo de pilar (SGX.Stage, SGX.System, SGX.Story, SGX.Spark).

Sus funciones principales, según su código:

- Reproductor de video HTML5 con controles propios: play/pausa, saltar al siguiente video, silencio, pantalla completa y barra de progreso clicable para saltar a cualquier punto del video.
- Cola de reproducción renderizada en pantalla: al hacer clic en una tarjeta se carga ese video, y al terminar uno la app avanza sola al siguiente (el autoplay espera la primera interacción del usuario, como exigen los navegadores).
- Encabezado con marca, navegación y avatar de perfil, y un toast de estado que avisa los cambios (por ejemplo, qué video se cargó).
- Es una app de DOM puro: HTML, CSS y JavaScript en un solo archivo, con Tailwind por CDN, sin canvas ni WebGL.

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `14aa390d`.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`: panel, botón, glow, status, LED, readout, campos, sliders y escala de tipos) en el head, antes del CSS propio de la app, con la importación oficial de fuentes (Orbitron, Chakra Petch, Exo 2, Share Tech Mono). Sin bloques `@theme` de Tailwind v4: el de fuentes se emitió como `:root` equivalente, porque esta app usa el CDN de Tailwind v3.
- **CSS propio migrado a tokens (mismos selectores, valores SGX):** el rosa de marca `#f43f5e` pasó a `var(--SGX_Yellow)` en la marca, la barra de progreso y su knob; el cuerpo pasó a fondo `var(--SGX_Black_Base)`, texto `var(--SGX_Cream)` y fuente Exo 2 (`var(--font-body)`); los radios de la barra de progreso pasaron de 2px a 0; el toast pasó de píldora (radio 30px) a panel con corte de 45 grados de 10px, fondo `var(--panel)`, borde `var(--panel-line)` y tipografía Share Tech Mono.
- **Header rehecho como Encabezado HUD del MCP**, integrado en el header propio de la app: índice `01` en mono, LED oficial con el color del pilar Story (#32527B), `SGX.Story` en Chakra Petch, separador `//`, miga "BrainFlix" en gris y línea de escaneo animada con el keyframes oficial del sistema. El onclick original del título se conservó tal cual.
- **Clases `sgx-*` añadidas sin quitar ninguna existente:** el botón Play quedó envuelto en `sgx-glow` (glow amarillo oficial al hover/foco); el título del video ganó `sgx-type-title-sm` y el subtítulo `sgx-type-telemetry`; la sección de la cola ganó `sgx-panel` y su título `sgx-panel__title`; el toast ganó `sgx-status`.
- **Avatar de perfil migrado:** el gradiente rosa a púrpura pasó a cobre a amarillo SGX (#B87000 a #FDCC0D) con sombra amarilla, y su forma de redondeada a recta (`rounded-none`).
- **Identidad:** título `SGX.Story // BrainFlix`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica de la app no se modificó; los cambios en JavaScript fueron solo valores visuales, listados en el reporte de campaña. (En esta app el JavaScript quedó byte a byte idéntico al original, verificado por hash.)

## Qué quedó sin migrar

- Las tarjetas de la cola se generan dentro del propio JavaScript (template de la función de render de la cola) con un hover rosa `#f43f5e`: no se tocaron porque la regla de esta conversión es no modificar el script. Su hover seguirá rosa hasta que una fase futura autorice tocar ese template.
- El botón oficial `sgx-btn` no se aplicó a los botones de control: son botones de icono y la regla propia `.control-btn` de la app anula su fondo y borde, y su padding desalinea la barra de controles. Quedaron con el CSS ya migrado, y el Play con el glow oficial.
- `sgx-range` y `sgx-field` no aplican: la app no tiene inputs ni sliders de formulario; su único "slider" es la barra de progreso del video, ya migrada.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
