# DOMino Vector · Logos a SVG

**Qué es:** una herramienta de The DOM Studio Web que convierte un logo en imagen (PNG, JPG, WebP) en un archivo SVG vectorial: se agranda sin perder calidad y sirve para imprenta, cartelería, webs y apps. Todo se procesa en el navegador; la imagen no se sube a ningún servidor y no tiene costo por uso.

**Para quién:** para Daniel y su equipo, cuando un cliente no tiene su logo en vector (pasa con la mayoría: X5, FINANCO, comercios chicos).

**Dónde está:** artefacto «DOMino Vector · Logos a SVG» en claude.ai (https://claude.ai/artifact/UjEh49tzB3bCrZBVeVcMQE).

## Cómo se usa, paso a paso
1. Tocar **Subir logo** y elegir la imagen. También se puede arrastrar sobre las vistas o pegarla con Ctrl+V.
2. A la izquierda se ve el **Original** y a la derecha el **SVG**. Con los botones **Transparente / Blanco / Negro** se cambia el fondo de las dos vistas, y con **Ver de cerca** se amplía (se mueve con el dedo o el mouse).
3. **Tipo de logo** (arriba de todo, a la derecha):
   - **Plano:** para logos de colores lisos (X5, MotorPlan). Limpia los bordes y deja un SVG liviano.
   - **Con detalles:** para logos con relieve, sombras o letras finas. Usa hasta 12 tonos y no recorta los trazos delgados. El archivo queda pesado (puede pasar 1 MB).
   - **Silueta:** separa el dibujo de la base por el color (no por el brillo). Es el mejor modo para medallones y letras grabadas, como el logo de The DOM, y para vinilo, láser, bordado o sellos. Deja dos colores: el dibujo y la base. Con **Corte entre dibujo y base** se ajusta: bajarlo si se pierden partes de las letras, subirlo si se pegan manchas o brillos de la base. Con **Quitar** en la base queda solo el dibujo.
4. **Colores:** en automático detecta los colores planos del logo. Si sobra o falta alguno, mover **Cantidad de colores**. Cada color se puede cambiar por el código exacto de la marca (por ejemplo #E31B23) o quitar con **Quitar**.
5. **Fondo:** viene activado **Quitar el fondo**. Si quedan restos alrededor del logo, subir la **Tolerancia**; si se come partes del dibujo, bajarla.
6. **Trazo:** **Suavidad** (menos = esquinas filosas, más = curvas redondeadas), **Limpieza de manchas** (borra puntitos sueltos) y **Precisión** (Máxima por defecto: mejor detalle en letras chicas).
7. **Descargar SVG** guarda el archivo con el nombre del logo. **Copiar código** copia el SVG para pegarlo en una web o en otro programa. **Valores iniciales** vuelve todo a como estaba.

## Preguntas frecuentes
- **¿Sirve para cualquier imagen?** Funciona muy bien con logos, íconos, ilustraciones planas, firmas y sellos. Con fotos o logos con degradés, brillos o efecto metálico, el resultado sale en tonos planos (pasa con cualquier vectorizador): conviene usar la versión plana del logo.
- **Se come partes de las letras o del dibujo:** probar el modo **Silueta** (o **Con detalles**) en lugar de **Plano**.
- **Las letras chicas salen deformadas:** usar la imagen más grande que haya del logo y dejar **Precisión** en Máxima.
- **Quedó un contorno o restos del fondo:** subir la tolerancia del fondo o quitar el color sobrante con **Quitar**.
- **¿Cómo pongo el color exacto de la marca?** Tocar el cuadrado del color o escribir el código en el recuadro de al lado.
- **No me deja descargar:** usar **Copiar código**, pegarlo en el Bloc de notas y guardarlo como «logo.svg».
- **¿Se guarda la imagen en algún lado?** No: todo pasa en el teléfono o la computadora de quien la usa.

## Detalle técnico (para The DOM)
- Motor: Potrace (el mismo de Inkscape) compilado a WebAssembly (esm-potrace-wasm 0.5.1), incluido en la página.
- Proceso: detecta el fondo (transparencia o color del borde), agrupa los colores en zonas planas (k-means en Lab, ignorando bordes difuminados), asigna los bordes solo a colores vecinos, traza una capa por color y apila las capas sin rendijas.
- Desarrollado por The DOM Studio Web.
