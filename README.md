# Guía visual de tarot

Fichas de estudio de los 78 arcanos (22 Mayores y 56 Menores), con ilustraciones propias dibujadas en SVG.
Cada carta sigue el mismo orden: esencia, significado, símbolos, lado luz, lado sombra, amor, trabajo y dinero, espiritualidad, consejo y reflexión.

## Cómo usarla

Es una página estática: abrí `index.html` en el navegador. Necesita internet solo para cargar las tipografías de Google Fonts.

## Publicarla en GitHub Pages

1. Creá un repositorio nuevo en GitHub y subí estos archivos (`index.html`, `README.md` y `.nojekyll`).
2. En el repositorio entrá a **Settings > Pages**.
3. En **Build and deployment**, elegí **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. Guardá. En unos minutos la guía queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Cómo editar el contenido

Los textos están dentro de `index.html`, en el bloque `<script>`: la lista `D` tiene los Arcanos Mayores y la lista `MN` los Menores (uno por palo). Las ilustraciones de los Mayores están en el HTML, dentro de la plantilla `<template id="tpl">`.
