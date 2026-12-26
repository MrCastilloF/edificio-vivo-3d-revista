# Design — EDIFICIO VIVO · Edición Revista 3D

**Direction:** *La revista de obra* — una portada de arquitectura donde la maqueta es la historia principal.
**Surface:** `index.html` · Experience · light paper world · seed: `seed:76e805152936ff72`.
**Authority:** user pin (Claude Code-like warm terracotta + large magazine type) and the product truth in `PRODUCT.md`.

## One sentence

La red de un edificio de cuatro niveles se cuenta como **reportaje de arquitectura**: papel cálido, tipografía enorme y una maqueta de arcilla terracota que se explora como objeto de portada.

## World, material and palette

| Token | Value | Uso |
|---|---|---|
| `--bg` | `#f1e9db` | Papel cálido de la hoja (grano sutil, sin ruido fuerte) |
| `--ink` | `#271d17` | Tinta café: titulares, texto, riel de recorrido |
| `--ink-soft` | `#4c3d31` | Cuerpo de lectura y texto secundario |
| `--muted` | `#655447` | Metadatos; ≥5.0:1 sobre el peor fondo del gradiente |
| `--coral` | `#b64c2e` | Terracota de acento y conexión con el pin del usuario |
| `--coral-soft` | `#8f3a22` | Terracota profundo para botones y contraste AA |
| `--cyan` | `#347a73` | Petróleo salvia para el flujo PoE |
| `--amber` | `#a8782f` | Ocre para GPI-145 y acentos editoriales |
| `--green` | `#5b7760` | Salvia de la maqueta |
| Story panel | `#b04b2f → #aa472c → #a34027` | Bloque terracota de la historia; texto `#fff4e6` (4.97–5.82:1) |

- **Materia:** papel mate, bordes de tinta de 1–1.5 px, sombras suaves con desplazamiento (sin sombras duras),
  relleno plano. Los paneles de la columna izquierda **no son tarjetas**: son secciones editoriales con filete.
- **Anti-referencia:** tablero azul nocturno, neón cian/coral, glassmorphism. El mundo anterior queda solo como
  procedencia del código; la nueva autoridad es esta edición.
- **Escena:** arcilla/papel — losas terracota, muros marfil, follaje salvia, madera cálida, pantallas ámbar.
  Fondo arena `#eadcc8`; luces cálidas; bloom reducido. Etiquetas de dispositivo en tinta oscura con texto marfil.

## Typography

| Rol | Familia | Tamaño / tratamiento |
|---|---|---|
| Titular | Bricolage Grotesque 800 (woff2 variable) | `clamp(48px, 4.35vw, 68px)`, `line-height:.82`, tracking `-.065em` |
| Acento editorial | Instrument Serif 400 itálica | 1.19em del titular, terracota; dos líneas “en / movimiento.” |
| Historia | Instrument Serif 400 | 35px, marfil, `line-height:.93` |
| Título de nivel | Bricolage Grotesque 800 | 15.5px versalitas, tinta |
| Cuerpo / UI | Atkinson Hyperlegible Next variable | 14.2–16px body; 11–13px controles y metadatos; piso **11px** |
| Datos técnicos | Cascadia Mono / mono local | Labels, folios, números tabulares; no se usa como disfraz decorativo |

- Medida de lectura: lede ≤38ch; párrafo de historia ≈288px (≈42–46 caracteres en 13.2px).
- `text-wrap: balance` en titulares; `h1` con salto editorial a tres líneas.
- Fuentes **self-hosted** en `assets/fonts/` (8 WOFF2, subsets latin/latin-ext). Sin Google Fonts en runtime.
- Contraste: ink/paper 13.67:1 · soft/paper 8.63:1 · terracota/paper 4.29:1 (solo texto grande; 3.61 sobre el
  peor extremo del gradiente) · botón marfil sobre coral-soft 7.13:1 · cuerpo de historia ≥4.97:1 · metadatos
  sobre panel ≥4.6:1. `--dim` ya no es un gris tenue: es café 4.60:1.
- Se conserva una única entrada animada (`hojaEntra`) y se respeta `prefers-reduced-motion`.

## Composition

**Desktop ≥1121px** · retícula asimétrica de tres columnas `335px / 1fr / 326px` (máx. 1760px de ancho):
- Izquierda: titular gigante + lede + nota de edición; “Niveles” como índice numerado; “Exploración” en filetes.
- Centro: placa 3D enmarcada en tinta, 7px de radio, sombra suave; HUD y rótulo de etapa en papel.
- Derecha: **bloque terracota** con la historia (sin caja genérica); debajo ficha BOM en papel; botón BOM
  adhesivo al pie de la columna si el contenido excede la altura; créditos en mono.
- Pie: riel de recorrido en tinta, números en círculo, etapa activa terracota; línea de progreso de 2px.
- Respiración: app padding 12/30/10, gap 10; el viewport mide 742px de alto a 1440×900.

**1121–1280px** · mismas tres columnas con anchos 300 / 1fr / 305 y gaps de 16.
**901–1120px** · dos columnas: `[Niveles | placa 3D]` y debajo historia/ficha en dos paneles; la página hace scroll.
**≤900px** · una columna: `placa 3D → título y controles → historia/ficha → riel de recorrido`. El viewport toma
63vh (máx. 720px); el riel deja de ser sticky para no tapar contenido.
**≤620px** · app padding 10; chips compactos; botones ghost solo icono con `aria-label`; ficha BOM a ancho total.
**Altura ≤860px y ancho >1120** · se permite scroll de página; nunca se recortan los controles.

## Motion

- **Una entrada autoral:** `hojaEntra`: opacidad 0→1, `translateY(16px)`→0, `blur(6px)`→0 con
  `cubic-bezier(.16,1,.3,1)` 0.72s. Entradas escalonadas: viewport `.05s`, historia `.10s`, niveles `.11s`,
  controles/ficha `.17s`, riel `.20s`.
- Movimiento continuo de la escena: flujos de partículas por AP, 4 uplinks OM4, nube, halos de AP.
  Cámara con tween por etapa; `prefers-reduced-motion` corta animaciones y transiciones.
- Interacción: hover eleva botones 1px; foco visible terracota de 3px; selector de piso activo invierte a tinta.

## States and controls

- Pisos: normal / hover / activo (tinta + numeral terracota) / atenuado (en foco de piso).
- Toggles: `aria-checked`; píldora activa terracota con borde. Slider: track 4px terracota y thumb marfil.
- Historia: tag por etapa, título, párrafo, chips de datos, pie ilustrativo; el bloque usa degradado terracota.
- BOM: `dialog` nativo; encabezado serif, tabla en hoja clara con cabecera tinta, sin precios; `Esc` cierra.
- Cargador: papel cálido y barra terracota. Error: tarjeta de papel con borde terracota.

## Files that carry the system

- `revista.css` — tokens, fuentes, composición y overrides sobre la base.
- `app.js` — paleta de escena (`initThree`), mapas de materiales por nombre, etiquetas de tinta, botones accesibles.
- `index.html` — capa `revista.css` después de `styles.css`; `intro-note` después del lede (no eyebrow).
- `scripts/verificar.mjs` — 104 comprobaciones de integridad, incluidas fuentes y tokens.

## Verification record

- `npm run verify`: 104/104 OK · QA Edge 159 headless 1440×900 y 390×844: 24/24 OK, 0 errores.
- Breakpoints medidos: 1440×900, 1280×800, 1024×768, 768×1024, 390×844, 320×700 — sin overflow horizontal
  ni titular recortado; controles alcanzables en todos.
- Impeccable detector: se corrigieron 59→23 avisos; desaparecieron los textos funcionales <11px, el eyebrow
  sobre el titular y la sombra dura. Quedan avisos **deliberados o residuales**: paleta crema (pin del usuario),
  serif itálica de portada (dirección de revista), paneles planos sin inset, metadatos de 11px y glow de
  reglas antiguas ya sobrescritas. No hay violaciones de contraste AA abiertas en texto normal.

## Maintenance rules

1. No introducir un tercer color con voz propia: terracota es acción, petróleo es PoE, ocre es GPI-145, tinta es lectura.
2. Las secciones de la izquierda no se convierten en tarjetas: el ritmo lo da el filete, no una caja.
3. Cualquier texto funcional nuevo tiene piso de 11px y 4.5:1; el texto grande puede usar 3:1.
4. Las animaciones nuevas deben respetar `prefers-reduced-motion` y no competir con la entrada de la portada.
5. Toda afirmación de producto debe existir en `datos.js`/`PRODUCT.md`; los supuestos van etiquetados.
