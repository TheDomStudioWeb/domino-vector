# DOMino Vector · Logos a SVG

App web instalable (PWA) de **The DOM Studio Web** para pasar logos en PNG, JPG o WebP a **SVG** vectorial, sin costo por uso. Todo se procesa en el navegador: la imagen no se sube a ningún servidor.

**Dirección:** https://thedomstudioweb.github.io/domino-vector/

## Qué hace
- Quita el fondo (transparente o de color) con tolerancia ajustable.
- Tres modos: **Plano** (logos de colores lisos), **Con detalles** (relieve, sombras, letras finas) y **Silueta** (dibujo y base en dos colores, ideal para medallones, vinilo, láser y bordado).
- Detecta los colores y permite cambiar cada uno por el código exacto de la marca, o quitarlo.
- Compara original y SVG lado a lado, con fondo transparente, blanco o negro y vista de cerca.
- Descarga el SVG o copia su código.

## Archivos
- `index.html`: la app completa (interfaz y proceso).
- `potrace.js`: motor Potrace compilado a WebAssembly ([esm-potrace-wasm](https://github.com/tomayac/esm-potrace-wasm) 0.5.1, de Thomas Steiner), adaptado para cargarse como script.
- `sw.js`: funcionamiento sin conexión. **Subir `VERSION` al publicar cambios.**
- `manifest.webmanifest` e íconos: instalación en el teléfono y la computadora.
- `MANUAL_Claudio_DOMino_Vector.md`: manual interno para Claudio.

## Licencia
Potrace se distribuye bajo GPL-2.0 (ver `LICENSE-potrace.txt`). Esta app lo incluye, así que se publica bajo la misma licencia. Si en algún momento se quiere vender una versión cerrada, hay que cambiar el motor de trazado.

Desarrollado por The DOM Studio Web · Estructura y potencia digital · https://thedomstudioweb.github.io/
