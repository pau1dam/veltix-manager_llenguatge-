# Veltix Manager

Mini-sitio web navegable para la Quincena 2 del módulo **Lenguajes de Marcas y Sistemas de Gestión de Información (LMSGI)**.

## Descripción
Veltix Manager es una tienda ficticia de material deportivo. Su entidad central es el **producto deportivo** (calzado, ropa y accesorios). Eslogan: «Maneja tu vida».

## Estructura de carpetas
```text
veltix-manager-Projecto/
├── index.html          Inicio (con el artículo y su JSON-LD)
├── productos.html      Catálogo, tabla comparativa y tabla de stock
├── detalle.html        Ficha de producto (Zapatillas Running Pro)
├── categorias.html     Categorías
├── calzado.html        Calzado deportivo
├── ropa.html           Ropa deportiva
├── accesorios.html     Accesorios deportivos
├── ofertas.html        Ofertas
├── faq.html            Preguntas frecuentes
├── contacto.html       Datos de contacto y formulario
├── formulario.html     Registro de cliente con validación HTML5 (práctica de formularios)
├── css/styles.css      Hoja de estilos común: tokens de diseño en :root y componentes con estados
├── img/                Imágenes (con su atributo alt en el HTML)
├── casos_de_prueba.md  Casos de prueba del formulario
├── docs/               Memoria, decisiones, licencias, guiones de vídeo y reflexión sobre IA
│   ├── guia_componentes.html  Guía visual de los estados de botón, tarjeta e insignia (5.2)
│   ├── matriz_componentes.md  Matriz componente → estado → atributo → estilo (5.2)
│   └── pruebas_estados.md     Pruebas de data-state, teclado y contraste (5.2)
├── evidencias/         Capturas y casos de prueba (subcarpetas formulario/, tokens/ y componentes/)
└── drafts/             Versiones anteriores (tabla_v1, galeria_v1, formulario_v1, styles_v1, estados_v1)
```

## Funcionalidades hechas
- Tokens de diseño (colores, espaciado, tipografía, radios) definidos una sola vez en `:root` y usados en toda la hoja de estilos.
- Formulario de registro con `required`, `type`, `pattern`, `min`/`max` y `minlength`, y casos de prueba.
- Componentes (botón, tarjeta, insignia) con estados `default`, `hover`, `active` y `disabled` gestionados con `data-state`, foco visible con el teclado y contraste AA.
- Menú común a todas las páginas, con `aria-current="page"` y enlace «Saltar al contenido».
- Imágenes responsivas con `srcset` y `sizes` (480w y 768w).
- Dos tablas con `caption` y `th scope` (la de stock también usa `tfoot`), en `productos.html`.
- Formulario de contacto con validación del navegador (no envía mensajes reales).
- Artículo con imágenes y JSON-LD de tipo `Article` en `index.html`.

## Pendiente (previsto en la memoria)
`consejos.html`, `productos.json`, filtro con JavaScript, XML/RSS.

## Datos ficticios
Los precios, el stock y los datos de contacto son de ejemplo.
