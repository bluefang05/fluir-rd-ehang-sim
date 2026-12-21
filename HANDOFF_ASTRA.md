# Contexto de Handoff — FLUIR RD · VIP Edition (EHang 216S POV)

**Actualizado:** 2026-12-21  
**Archivo principal:** `index.html` (autocontenido: HTML + CSS + JS + shaders GLSL + Three.js `r160` vía CDN `cdn.jsdelivr.net`)

## 1. Estado actual verificado
- **Repositorio GitHub:** `https://github.com/bluefang05/fluir-rd-ehang-sim` (rama `main`)
- **Producción Netlify:** `https://fluir-rd-ehang-sim.netlify.app/` (`netlify.toml` con `publish = "."`, HTTP `200`)
- **Catálogo insignia (portafolio general, 16 productos):** `https://futedo-catalogo.netlify.app/`
  - Carpeta local: `c:\Users\manue\OneDrive\Desktop\proyectos\20_osfl\futedo\catalogo_insignia_futedo`
  - Commit: `97297ad` en `bluefang05/futedo-catalogo` (`assets/screenshots/fluir-rd-ehang-sim.webp` + entrada `fluirrd`)
- **Kit / propuesta para Karim Abu Naba’a:**
  - `c:\Users\manue\OneDrive\Desktop\proyectos\20_osfl\operacion_karim_y_cierre_2026\PLAN_EJECUCION_MAXIMA_PROBABILIDAD.md` (Sección 8)
  - *Nota:* `https://futedo-impacto-educativo.netlify.app/portfolio/propuesta-karim` no tiene carpeta fuente localizada dentro de este workspace; no sobrescribirla sin confirmar su ruta.

## 2. Arquitectura implementada en `index.html`
- **Render y post-procesado:** Three.js `r160` (`importmap` con `three` y `three/addons/`), `EffectComposer` + `RenderPass` + `UnrealBloomPass` (umbral `1.18`, evita halo lechoso en la tablet y cuero blanco) + `OutputPass`, y 3 mapas PBR generados con `PMREMGenerator`.
- **3 atmósferas interpoladas** (selector superior derecho o tecla `L`):
  - `Sol Caribe` (mediodía/tarde tropical brillante)
  - `Atardecer VIP` (hora dorada, `bloomStrength: 0.28`, `exposure: 1.00`, estrellas tempranas)
  - `Noche Faro` (`bloomStrength: 0.34`, `exposure: 1.08`, cielo estrellado, luces urbanas, tráfico con faros/luces traseras y haz vertical del Faro a Colón)
- **Cabina POV (`FLUIR · VIP 01`):**
  - Cámara pasajero derecho en `(0.30, 0.43, 0.22)`; mirada libre con mouse/touch, `WASD` / flechas, `R` para centrar y giroscopio solo en dispositivos táctiles.
  - Pilares aerodinámicos blancos con junta oscura exterior, fibra de carbono tejida (`CanvasTexture`), dos asientos curvos acolchados en rombos (`ExtrudeGeometry` biselado + `TubeGeometry` + reposacabezas ovalado con aro dorado), placa `FLUIR · VIP 01`, posavasos LED dorados y smartphone con reserva activa (`$100 USD · -42 MIN VS TAPÓN`).
  - `dashCarbon` con `openEnded = true`, recogido en `z = -0.58` para no cortar piernas ni dejar bordes junto a la rodilla.
  - Puntales de patines rebajados bajo el piso (`height = 0.20, y = -0.71`).
  - 8 brazos externos blancos anclados fuera del salpicadero (`p0 = (dirX * 0.82, -0.46, dirZ * 1.26 - 0.12)`) y 16 rotores coaxiales con *motion blur* GLSL proporcional al empuje + conos *spinner* cromados.
- **Oficial de vuelo / Copiloto 3D (`Michelle.glb`):**
  - Cargada vía `GLTFLoader` desde `https://cdn.jsdelivr.net/gh/mrdoob/three.js@r160/examples/models/gltf/Michelle.glb` (`CORS: *`, sin Draco).
  - Nombres de huesos sanitizados (`name.replace(/[:.\s]/g, '')`) para resolver el strip de `:` de Three.js (`mixamorig:Head` → `mixamorigHead`).
  - Postura sentada reclinada sobre el asiento izquierdo (`scale = 0.90`, `position = (-0.33, -1.13, 0.31)`), ambas manos descansando juntas sobre el regazo, respiración, inercia frente a `sim.roll`/`sim.pitch`, mirada reactiva al pasajero (`look.yaw > 0.52`) y supervisión de la tablet al cambiar de fase.
  - Accesorios: micrófono flexible con micro-LED cian en `mixamorigHead`, credencial `FLUIR RD · VIP CREW · 01` en `mixamorigSpine2`, luz cálida `pilotCourtesyLight` calibrada (`0.35` día, `0.45` atardecer, `0.62` noche). Incluye *fallback* orgánico en cápsulas/esferas si falla el CDN.
- **Tablet `Fluir OS` (`CanvasTexture` 1024×640 + `Raycaster`):**
  - Cabecera `AUTONOMOUS FLIGHT - FLUIR RD`, `C2 SATELITAL · IDAC OK`, `TARIFA VIP $100 · -42 MIN`, `ESTABILIDAD PID 99.8%`.
  - Mapa costero con `CORREDOR CERO TAPÓN` despejado arriba a la izquierda, `FARO A COLÓN` bajo la cruz amarilla sin recorte, `Río Ozama` y vertipuertos `H`.
  - 4 botones interactivos por `Raycaster`: `DESPEGUE VERTICAL`, `CRUCERO COSTERO`, `MODO ESTACIONARIO`, `ATERRIZAJE VERTIPUERTO`.
- **Física y audio:**
  - `PIDController` para altitud, `pitch`, `roll` y `yaw` con mezclador octo-coaxial (`16` rotores).
  - Audio eléctrico opcional (`Web Audio API`) + acorde de bienvenida y `speechSynthesis` (`es-DO`).
- **Entorno 3D actual (procedural):**
  - Función `coastX(z)` replicada en JS y GLSL (`oceanMat`).
  - Mar Caribe (turquesa arrecife → azul profundo, espuma animada y destello solar), trama urbana de Santo Domingo, skyline escalonado (podio + torre + corona) con `emissiveMap`, trío estilo Malecón Center, Obelisco Macho, Fortaleza Ozama, Puente Juan Bosch, Faro a Colón, 2 vertipuertos `H`, `140` vehículos con faros/luces traseras y `6` yates blancos con estelas en `V`.

- **Piloto / asiento (corregido 2026-12-21):**
  - Postura `Michelle.glb` recalibrada a `position = (-0.33, -1.055, 0.18)`, `Spine = -0.15`, `Spine1 = -0.05`, `Neck = +0.14`, `Head = +0.05`, piernas `UpLeg = +1.52 / Leg = -1.14 / Foot = -0.26` y giro de cabeza acotado a `-0.86 rad` para cero solapamiento con el respaldo curvo, pétalos laterales y reposacabezas.
- **Terreno zonal Santo Domingo (corregido 2026-12-21):**
  - Reemplazado el tablero repetitivo por `createSantoDomingoTerrainTexture()` (`2048×2048`) mapeado 1:1 al mundo `TERRAIN_BOUNDS` sobre las huellas OSM (`landRings`), con franja coralina y arenas doradas (Güibia/Montesinos), Damero colonial, Gazcue arbolado, avenidas arteriales, explanadas de Puerto Don Diego / Sans Soucí, Parque del Este con avenidas cruciformes alineadas al Faro a Colón, cruceros en puerto, tejados coloniales en terracota, torres del Malecón/Piantini con podio+corona, pluma estuarina real del Río Ozama y `day.fogDensity = 0.00015`.
- **Seguridad `dt` y batería:** `dt = clamp((nowMs - lastTime) * 0.001, 0, 0.05)` y `sim.battery` acotado a `[8, 100]` para evitar valores negativos/desbordados en el primer cuadro.

## 3. Próximo objetivo para Astra (Realismo *top view* adicional)
1. Calibrar o reemplazar la costa procedural `coastX(z)`, la boca del Río Ozama, los espigones de Sans Soucí, la ubicación/orientación exacta del **Faro a Colón** y la densidad/huella de edificios usando referencias *top view* reales (**OpenStreetMap / Sentinel-2 / vista satelital**, `18.47° N, 69.90° W`).
2. Ajustar la geometría externa visible del **EHang 216S** a sus dimensiones reales:
   - Envergadura punta a punta: **`5.73 m`** *(CAAC: `~5.61–5.63 m`)*
   - Largo total: **`~5.61 m`**
   - Altura: **`1.93 m`**
   - 8 brazos simétricos en estrella octogonal con 16 rotores coaxiales contrarrotativos.
3. Mantener un único `index.html` autocontenido sin romper:
   - Los 4 botones de la tablet (`Raycaster`)
   - La postura y animación de `Michelle.glb`
   - Las 3 atmósferas (`Sol Caribe`, `Atardecer VIP`, `Noche Faro`)
4. Antes de cerrar el turno:
   - Validar sintaxis del `<script type="module">` con `node --check`.
   - Probar en navegador real (`0` errores de consola/WebGL) vista frontal y vista izquierda (`A`) en `Sol Caribe` y `Noche Faro`.
   - Commit + push a `bluefang05/fluir-rd-ehang-sim` y redespliegue con `netlify deploy --prod --dir=.`.

## 4. Comandos rápidos
```powershell
cd "c:\Users\manue\OneDrive\Desktop\proyectos\10_productos\web\fluir-rd-ehang-sim"
python -m http.server 8765
# Validar y desplegar
netlify deploy --prod --dir=.
```
