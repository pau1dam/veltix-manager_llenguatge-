# Decisiones de diseño: galería de imágenes y artículo (index.html)

- **Contenido:** un artículo corto («Equípate para cada entrenamiento») dentro de `index.html`, con las dos imágenes del proyecto. La galería y la tabla de stock se integraron en `index.html` y `productos.html` para que el sitio tenga las 10 páginas previstas.
- **Imagen principal:** `Atletas.jpg` con `srcset` de dos tamaños (480w y 768w). No hay versión de 1920w porque la foto original mide 768 px de ancho y ampliarla solo perdería calidad.
- **sizes:** `(max-width: 800px) 100vw, 768px`. Resultado probado con DPR 1: 375 px carga 480w; 768 px y 1200 px cargan 768w.
- **width y height** en las imágenes para que la página no «salte» al cargar.
- **alt:** describe lo que se ve. El pie de foto (`figcaption`) es corto para no repetir el alt.
- **JSON-LD:** `Article` con dos `ImageObject`. La descripción de cada imagen es la misma que su alt. Las rutas son relativas porque el sitio se revisa en local; al publicarlo habría que poner URLs completas.
- **No se ha puesto `license` en el JSON-LD** porque todavía no está confirmada la procedencia de las imágenes (ver `licencias_recursos.md`).
- **Corrección:** `Atletas.jpg` era en realidad un archivo AVIF con extensión .jpg; se convirtió a JPEG real.
