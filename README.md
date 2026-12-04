# English Trainer · Aroa

Aplicación educativa offline para practicar el vocabulario de clase y 55 verbos irregulares. Está hecha únicamente con HTML, CSS y JavaScript, sin frameworks, servidor ni cuentas.

## Cómo abrirla

Abre `index.html` con Chrome o Edge. También funciona al publicarla en GitHub Pages.

## Archivos

- `index.html`: estructura de pantallas.
- `style.css`: diseño responsive.
- `data.js`: listas editables de vocabulario y verbos.
- `app.js`: ejercicios, corrección, sonidos, estadísticas y almacenamiento.

Para editar contenidos, modifica `ORIGINAL_VOCABULARY` y `ORIGINAL_VERBS` en `data.js`. Conserva los identificadores (`v01`, `b01`, etc.) para no perder el historial. Las respuestas alternativas se añaden en el último array de cada entrada.

## Guardado y copia de seguridad

El progreso se guarda en `localStorage` del navegador: ejercicios, fallos, aciertos a la primera, rachas, sesiones, configuración y contenidos activos. No se envían datos a ningún sitio. En «Mis resultados» se puede exportar un JSON e importarlo en otro navegador.

## GitHub Pages

1. Crea un repositorio y sube estos archivos a la rama principal.
2. En **Settings → Pages**, elige **Deploy from a branch**, selecciona la rama principal y `/ (root)`.
3. Guarda y abre la URL que GitHub muestre.

La aplicación no necesita conexión y no usa recursos externos.
