# verSOnoro

Sitio web de poesía con estética oscura (fondo negro, tipografía blanca y dorada) y guiños visuales old school tattoo (calaveras, serpientes y dagas).

## Estructura

- `index.html`: portada y sección de poemas sonoros.
- `styles.css`: estilo visual del sitio.
- `audio/README.md`: guía para añadir audios reales de recitado.

## Cómo acceder a la web

### Opción rápida (sin servidor)
1. Entra en la carpeta del proyecto.
2. Haz doble clic en `index.html` o ábrelo manualmente en tu navegador.

### Opción recomendada (servidor local)
1. Abre una terminal en la raíz del proyecto.
2. Ejecuta:
   ```bash
   python3 -m http.server 8080
   ```
3. Abre en tu navegador: `http://localhost:8080`
4. Para detener el servidor: `Ctrl + C`

## Cómo editar contenido

1. Sustituye los poemas de ejemplo por los tuyos en `index.html`.
2. Añade archivos `.mp3` en la carpeta `audio/` y actualiza las rutas `<source src="...">`.
3. Duplica bloques `.poem-card` para agregar más poemas con su audio vinculado.
