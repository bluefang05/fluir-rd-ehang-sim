# FLUIR RD · VIP Edition — Simulador POV EHang 216S (Santo Domingo)

Prototipo 3D interactivo autocontenido en un solo archivo HTML (`index.html`) con Three.js `r160`, shaders GLSL personalizados, post-procesado `UnrealBloomPass`, mapas de entorno PBR (`PMREMGenerator`), controlador PID multi-rotor de 16 motores y síntesis de audio eléctrica con Web Audio API.

## Características principales

- **Cabina POV EHang 216S (`FLUIR · VIP 01`):** asiento derecho con mirada libre suave (`arrastrar`, `WASD` / `flechas`, `R` para centrar y giroscopio opcional en móvil), pilares aerodinámicos blancos, fibra de carbono tejida, cuero acolchado en rombos, smartphone con la app Fluir (`$100 USD · -42 min vs tapón`) y 16 rotores coaxiales con *motion blur* proporcional al empuje.
- **Oficial de vuelo / Copiloto 3D (`Michelle.glb` vía CDN oficial de Three.js):** sentada en asiento curvo ergonómico, con micrófono flexible de aviación (micro-LED cian), credencial `FLUIR RD · VIP CREW · 01`, respiración, inercia física y mirada interactiva hacia el pasajero y la tablet.
- **Tablet / HUD `Fluir OS` interactiva (`CanvasTexture` + `Raycaster`):** mapa costero en vivo (`Malecón`, `Río Ozama`, `Faro a Colón`, vertipuertos `H`), telemetría viva (altitud, velocidad, batería, tiempo restante, `V/S`, `ESTABILIDAD PID 99.8%`, barras `R1..R8`) y 4 botones de fase de vuelo (`DESPEGUE VERTICAL`, `CRUCERO COSTERO`, `MODO ESTACIONARIO`, `ATERRIZAJE VERTIPUERTO`).
- **3 atmósferas en tiempo real** *(selector superior derecho o tecla `L`)*: **Sol Caribe**, **Atardecer VIP** y **Noche Faro**.
- **Santo Domingo costero:** shader GLSL del Mar Caribe (turquesa arrecife a azul profundo con espuma animada), Malecón con palmeras, farolas y tráfico con luces delanteras/traseras, yates blancos con estelas, skyline escalonado, Puente Juan Bosch, Obelisco Macho, Fortaleza Ozama, Faro a Colón y vertipuertos con `H` iluminada.

## Uso local

```bash
python -m http.server 8765
# Abrir http://localhost:8765/index.html
```

## Despliegue

Sitio estático desplegado en Netlify (`publish = "."`).
