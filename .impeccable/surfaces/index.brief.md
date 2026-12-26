# Surface brief — `index.html`

FORM: seed:76e805152936ff72 · mode: experience · redesign of EDIFICIO VIVO BOM demo
WORLD: **Edición Revista 3D** — un reportaje de arquitectura impreso en papel cálido; la maqueta es la portada.
BRIEF: El usuario pidió un cambio grande de aspecto y sensación: tipo revista, moderno y llamativo, letras
grandes y paleta terracota + claro inspirada en Claude Code, decidiendo el resto y conservando todos los
textos y funciones. Se trabaja en una copia/repo nuevo, público y anonimizado.

## 1. Job and audience
Preventa, TI y decisores que evalúan una red Fortinet para una sede nueva. Llegan desde una propuesta o un
enlace, en portátil; necesitan entender alcance y relación de equipos sin abrir un Excel. En móvil, vista rápida.

## 2. Outcome and proof
Deben poder recorrer 6 etapas, ver 17 equipos activos en su nivel, entender 9 AP Wi-Fi 7 y abrir las 9 líneas
del BOM. La prueba está en la propia escena y en la tabla modal, no en métricas inventadas. Sin cliente,
contactos ni precios.

## 3. Selected direction
**La revista de obra.** La torre de cuatro niveles se presenta como pieza de portada sobre papel arena,
terracota y tinta. Titular enorme en Bricolage Grotesque + acento en Instrument Serif itálica. Índice de
niveles a la izquierda; bloque de historia terracota a la derecha; ficha BOM en papel; riel de recorrido en tinta.
La maqueta 3D se reinterpreta como modelo de arcilla (losas terracota, muros marfil, salvia, ámbar).
Pin del usuario: letras grandes, terracota + claro, tipo revista, moderno/llamativo. Antirreferencia: el
tablero azul nocturno con neón y glass de la versión anterior.

## 4. Scope and boundaries
Se preservan todos los textos de `datos.js` (BOM, niveles, notas, servicios), flujos, estados, atajos, API
`window.__DEMO__`, seis etapas, BOM modal sin precios, disclaimers. Nuevo repositorio y nueva hoja de estilo
`revista.css`. Sin backend, sin CDN, sin build; fuentes auto-hospedadas. El repo anterior no se modifica.

## 5. States and ranges
17 equipos / 32 unidades / 9 líneas / 9 AP / 4 niveles / 6 etapas / 12 meses / 40 h. BOM v1.0 vigente.
Textos largos por etapa en la columna de 324 px; a >900 px puede haber scroll interno de la ficha, con
botón BOM sticky. Responsive 1440, 1280, 1024, 768, 390, 320. Estados hover, activo, foco, cargando, error,
reducido por movimiento.

## 6. Interaction and layout
Desktop 3 columnas asimétricas 335 / 1fr / 326; 1120–901 dos columnas + scroll; ≤900 una columna.
Controles operables por ratón y teclado (`1–6`, `←→`, `Espacio`, `Esc`), foco visible, modal nativo.
El 3D conserva órbita/zoom/selección/toggles/slider y partículas; la cámara acompaña las etapas.
El movimiento propio es una entrada `hojaEntra` con blur y elevación, más los flujos de la escena.

## 7. Constraints and decisions
- Palabra del usuario como autoridad para el pin visual; resto de decisiones tomado por el agente ("decide tú").
- Tipos: Bricolage Grotesque, Instrument Serif, Atkinson Hyperlegible Next, WOFF2 local (OFL).
- Texto funcional ≥11 px y AA en texto normal. Terracota oscurecido a #b64c2e/#8f3a22 para cumplir.
- Sin sombras duras; paneles izquierdos planos con filete; sin eyebrow sobre el titular.
- Ficha BOM accesible; sin agotar presupuesto de rendimiento (misma escena Three.js).
- Decisiones aceptadas del detector: paleta crema y serif itálica (pin del brief), metadatos a 11 px.
