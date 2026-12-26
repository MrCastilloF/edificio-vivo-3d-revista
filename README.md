# EDIFICIO VIVO · Edición Revista 3D

**Demo publicada:** [https://mrcastillof.github.io/edificio-vivo-3d-revista/](https://mrcastillof.github.io/edificio-vivo-3d-revista/)  
**Repositorio:** [github.com/MrCastilloF/edificio-vivo-3d-revista](https://github.com/MrCastilloF/edificio-vivo-3d-revista)

![EDIFICIO VIVO · Edición Revista 3D](assets/capturas/01-portada.png)

Rediseño editorial de la demo **EDIFICIO VIVO · BOM completo**. La misma torre de cuatro niveles,
los mismos 17 equipos activos, las mismas seis etapas y el mismo BOM completo —ahora en papel cálido,
terracota y tinta, con titulares a escala de revista.

> **Caso anonimizado.** El repositorio no contiene nombre del cliente, contactos ni precios.

## La nueva dirección

La maqueta dejó de ser un tablero azul nocturno y pasó a ser **una portada de revista de arquitectura**:
- **Papel cálido** `#f1e9db`, tinta café `#271d17`, **terracota** `#b64c2e` y acentos ocre / salvia / petróleo.
- **Bricolage Grotesque** variable para titulares y cifras; **Instrument Serif** itálica para el acento editorial;
  **Atkinson Hyperlegible Next** para lectura; labels técnicos en mono. Todas auto-hospedadas en `assets/fonts/`.
- **La escena 3D cambia de mundo:** losas terracota, muros marfil, mobiliario madera/salvia, pantallas ámbar,
  etiquetas de tinta oscura y flujos verde‑petróleo / ocre. Fondo arena, luces cálidas y bloom contenido.
- **Composición tipo revista:** titular enorme “La red, en movimiento.”, índice de niveles, placa 3D central
  enmarcada, historia en bloque terracota, ficha BOM en papel y riel de recorrido en tinta.
- **Movimiento contenido:** una entrada editorial `hojaEntra` (blur → nítido, 0.72 s), cámara guiada,
  flujos de datos en movimiento y pulsos de AP; respeta `prefers-reduced-motion`.
- **Accesibilidad:** texto funcional desde 11 px, contraste AA en texto normal, foco visible, botones con
  `aria-label` en modo icono, modal `dialog` con cierre por Escape y contraste cálido sin grises neutros.

El sistema está documentado en [`DESIGN.md`](DESIGN.md) y la verdad del producto en [`PRODUCT.md`](PRODUCT.md).

## Qué contiene

- **17 equipos activos · 32 unidades · 9 líneas de BOM · 12 meses de licenciamiento.**
- **Capa de red 3D propia:** 2× FortiGate-120G, 2× FortiSwitch-348G, 3× FortiSwitch-148F,
  1× FortiSwitch-124G-FPOE, 9× FortiAP-241K; hardware procedural con frontal de puertos, LEDs, halos,
  etiquetas 3D y flujos por AP + 4 uplinks OM4.
- **4 niveles ilustrativos:** N01 Núcleo técnico y acceso (MDF) · N02 Administración y operaciones ·
  N03 Creación y auditorio · N04 Dirección y terraza.
- **6 etapas narradas:** Edificio → Niveles → Perímetro → Núcleo → Borde → BOM.
- **Exploración:** órbita, zoom, selección de piso por lista/píldora/escena, separación de pisos, toggles de
  **Capa de red**, **Flujos de datos** y **Fachada de vidrio**, recorrido automático con pausa, `Esc`.
- **BOM completo:** botón superior, botón lateral adhesivo (si la ficha requiere scroll) y ficha modal con
  las 9 líneas, descripción oficial, cantidades y sin precios.
- **Servicios:** 40 h de configuración, aprovisionamiento y activación, mostradas en la ficha del BOM.

## Datos del BOM (sin precios)

| # | Producto | No. de parte | Cant. |
|---:|---|---|---:|
| 1 | FortiGate-120G (FortiCare + FortiGuard UTP, 12 meses) | FG-120G-BDL-950-12 | 2 |
| 2 | FortiAP-241K (Wi-Fi 7, región A) | FAP-241K-A | 9 |
| 3 | FortiCare Premium Support · FortiAP-241K, 1 año | FC-10-P241K-247-02-12 | 9 |
| 4 | FortiSwitch-148F | FS-148F | 3 |
| 5 | FortiCare Premium Support · FortiSwitch-148F, 1 año | FC-10-148FN-247-02-12 | 3 |
| 6 | FortiSwitch-124G-FPOE | FS-124G-FPOE | 1 |
| 7 | FortiCare Premium Support · FortiSwitch-124G-FPOE, 1 año | FC-10-S24GF-247-02-12 | 1 |
| 8 | FortiSwitch-348G | FS-348G | 2 |
| 9 | FortiCare Premium Support · FortiSwitch-348G, 1 año | FC-10-348GN-247-02-12 | 2 |

**Servicios:** configuración, aprovisionamiento y activación — **40 h de ingeniería**. Se muestran como
servicio complementario, no como SKU de hardware.

## Límites y supuestos (leer antes de presentar)

- La torre es una **maqueta conceptual**: los cuatro niveles, su ambientación y la ubicación de los equipos
  **no corresponden a planos reales, ni al número final de pisos, ni a un levantamiento del cliente**.
- **HA** entre los dos FortiGate, **LAG 2× DAC** FG↔348G y 348G↔348G, y la distribución de **3 AP/piso**
  son supuestos de diseño para explicar el alcance del BOM. No constan como diseño final.
- El **PoE 802.3at directo** solo existe en el piso 2 desde el FortiSwitch-124G-FPOE (780 W máx., 24 puertos
  2.5G). En pisos 1 y 3 los AP requieren **inyector GPI-145** o un switch PoE adicional: flujos ámbar.
- **Óptica, DAC, cableado Cat6A, patch panels, patch cords, inyectores GPI-145, racks, PDU, UPS y
  canalizaciones no están en el BOM de productos**. El demo solo dibuja el sentido de los flujos.
- La banda de **6 GHz** depende del dominio regulatorio; la cobertura de los 9 AP requiere radioenlace
  sobre plano.
- Se usa el **BOM v1.0 vigente de 12 meses**. Las variantes parciales de otros proveedores no se mezclan.
  Sin precios, costos, descuentos ni condiciones comerciales en el repositorio.
- La base GLB viene de la maqueta `edificio-vivo-3d` del autor: se usan `NIVEL_01`, `NIVEL_02`,
  `NIVEL_05`, `NIVEL_06`, recompuestos como torre de cuatro niveles; se retira el FortiGate-100F heredado.

## Uso local

Requisitos: Node.js 18+ (sin dependencias npm).

```bash
npm run serve      # http://127.0.0.1:4173/
npm run verify     # integridad estática: 104 chequeos
```

También funciona con `python -m http.server 4173` dentro de la carpeta. Debe servirse por HTTP, no `file://`.

| Acción | Cómo |
|---|---|
| Orbitar / acercar | Arrastrar / rueda |
| Seleccionar piso | Lista «Niveles», píldoras numeradas o clic en una escena |
| Separar pisos | Deslizador «Separación de pisos» |
| Capa de red / Flujos / Fachada | Interruptores del bloque «Exploración» |
| Reproducir / pausar | Botón «Reproducir recorrido» o `Espacio` |
| Etapas | Botones del riel inferior o teclas `1`–`6`; `←`/`→` adyacentes |
| BOM completo | Botones «BOM completo» / «Ver las 9 líneas del BOM» |
| Volver al inicio | «Vista general» o `Esc` |

## Arquitectura del proyecto

| Ruta | Uso |
|---|---|
| `index.html` | Único documento autoejecutable: UI, modal BOM, SVG de iconos, metadatos. |
| `styles.css` | Base estructural del visor y la interfaz; el tema vive aparte. |
| `revista.css` | **Sistema visual nuevo:** fuentes, tokens cálidos, composición editorial, modal, responsive. |
| `app.js` | Three.js: GLB local, torre de 4 niveles, capa de red procedural, flujos, narración, UI y eventos. |
| `datos.js` | **Fuente única editable** del BOM, totales, pisos, servicios y notas. Sin cliente ni precios. |
| `assets/fonts/` | Bricolage Grotesque, Instrument Serif y Atkinson Hyperlegible Next en WOFF2 local (OFL). |
| `assets/modelo/edificio.glb` | Base arquitectónica local, GLB 2.0; sin descargas remotas. |
| `assets/modelo/edificio.json` | Metadatos de la torre y nodos del GLB. |
| `assets/capturas/` | Capturas reales del rediseño, modal, móvil, hoja de contacto y `qa.json`. |
| `assets/iconos/` | Iconos Fortinet de apoyo documental. |
| `vendor/` | Three.js r169 y add-ons locales (MIT). |
| `source/build_edificio.py` | Script Blender original de la maqueta base (procedencia). |
| `serve.mjs` | Servidor estático local sin dependencias (incluye MIME de woff2). |
| `scripts/verificar.mjs` | Verificación de integridad `npm run verify`. |
| `DESIGN.md` / `PRODUCT.md` | Sistema de diseño y verdad del producto para mantener la dirección. |
| `.github/workflows/verify.yml` | Verificación automática en cada push a `main` (Node 22). |

### Cómo se construyó el giro visual

- `revista.css` carga después de `styles.css` y reemplaza color, tipografía, ritmo, radios, sombras y composición;
  conserva la estructura funcional y los selectores del visor.
- `app.js` retematiza la escena en `initThree()` (fondo, niebla, luces, grid, bloom) y reinterpreta los
  materiales del GLB por nombre (`MAT_Slab_Azul` → terracota, `MAT_Muro_Azul` → marfil, etc.).
- Los dispositivos de red se recolorean a tinta/petróleo/ocre; las etiquetas pasan a placas de tinta con
  texto marfil.
- No hay CDN, backend, build obligatorio, cookies ni analítica: **todo activo se sirve desde el repo**.

## Verificación

- `npm run verify`: **104 verificaciones OK, 0 fallos** (BOM, GLB, fuentes, capturas, autocontenido, privacidad).
- QA real con **Edge 159 headless + CDP** a 1440×900 y 390×844: **24/24** checks, 0 errores JS, 0 de consola,
  0 peticiones fallidas. Cubre piso, slider, 3 toggles, teclado, modal BOM, hotspot, autoplay/pausa y móvil.
- QA contra la **URL publicada**: **9/9**, con fuentes y tema cargados, etapas Perímetro/Borde/BOM, modal y móvil.
- Responsive medido a **1440, 1280, 1024, 768, 390 y 320 px**: sin scroll horizontal ni titular recortado.
- Contraste AA verificado en texto normal. El detector Impeccable quedó en 23 avisos no bloqueantes:
  metadatos de 11 px, paneles planos deliberados, la serif itálica y la paleta crema pedidas por el usuario,
  más residuos ya sobrescritos del CSS base.
- Evidencias: [`assets/capturas/qa.json`](assets/capturas/qa.json) · [`contact-sheet.png`](assets/capturas/contact-sheet.png).

![Recorrido por las seis etapas](assets/capturas/contact-sheet.png)

## Publicación y mantenimiento

El sitio es **estático y autoejecutable**. GitHub Pages lo publica desde la **rama `main`**, raíz del
repositorio (`.nojekyll` incluido); no hay compilación remota ni secretos. Cada push dispara el workflow
**«Verificar integridad»** (`npm run verify` en Node 22).

**URL estable:** https://mrcastillof.github.io/edificio-vivo-3d-revista/  
Origen de Pages: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.

### Actualizar contenido

1. Edita `datos.js` (SKU, cantidades, `TOTALES`, textos de `PISOS`, `SERVICIOS`, `NOTAS`).
2. Si cambia el alcance, ajusta la narrativa de etapas en `app.js` / `datos.js`.
3. Cambios visuales: edita `revista.css` y respeta los tokens de color y tipos de `DESIGN.md`.
4. Ejecuta `npm run verify`, prueba local y haz push a `main`. Pages se actualiza solo.

```bash
npm run verify
git add -A
git commit -m "EDIFICIO VIVO · edición revista 3D"
git push origin main
```

## Procedencia y créditos

- Rediseño editorial y curaduría: preventa de infraestructura, COEM.
- Motor: Three.js r169 MIT (vendor local, licencia incluida).
- Base arquitectónica: GLB de `edificio-vivo-3d` del autor, recompuesto para esta demo.
- Fuentes: The Bricolage Grotesque Project Authors, The Instrument Serif Project Authors y The Atkinson
  Hyperlegible Next Project Authors; SIL Open Font License 1.1, self-hosted (textos completos en
  `assets/fonts/OFL-*.txt`).
- Nombres de producto y especificaciones: BOM v1.0 y documentación del fabricante; uso ilustrativo.
- **Caso anonimizado:** sin nombre del cliente, contacto, ubicación real ni precios.
