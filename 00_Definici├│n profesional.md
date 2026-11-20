# Memoria descriptiva del proyecto: Veltix Manager

**Módulo:** Lenguajes de Marcas y Sistemas de Gestión de Información (LMSGI)  
**Curso:** ASIX 2026–2027  
**Proyecto:** Tienda de material deportivo  
**Autor:** [Escribe tu nombre]

## Ficha técnica del proyecto

| Campo | Respuesta |
|---|---|
| Nombre y eslogan | Veltix Manager — «Veltix Manager: Maneja tu vida» |
| Descripción | Tienda web de material y equipamiento deportivo. |
| Público objetivo | Deportistas, aficionados al deporte y personas que quieren empezar a practicarlo. |
| Objetivo principal | Mostrar y vender productos deportivos. |
| Menú principal | Inicio, Productos, Categorías, Ofertas, Consejos deportivos, Preguntas frecuentes y Contacto. |
| Páginas previstas | Inicio, Productos, Detalle de producto, Categorías, Calzado, Ropa deportiva, Accesorios, Ofertas, Preguntas frecuentes y Contacto. |
| Funcionalidades principales | Catálogo, detalles de productos, filtros, formulario de contacto y tabla comparativa. |
| Datos JSON/XML/RSS | Productos, información organizada de productos y novedades de la tienda. |
| Diseño | Fondo claro, texto oscuro, detalles verdes y amarillos. |
| Tecnologías | HTML, CSS, JavaScript, JSON, XML y RSS. |

# Bloque A. Identidad y propósito del sitio

### 1. ¿Cuál es el nombre de tu sitio web y por qué lo has elegido? Propón un eslogan.

El nombre de la web es **Veltix Manager**. Lo he elegido porque suena moderno y transmite organización y control. El eslogan será «Veltix Manager: Maneja tu vida», relacionado con la importancia de mantener una vida activa.

### 2. Describe en 3–4 frases qué es tu web.

Veltix Manager es una tienda online de material deportivo. En ella los usuarios pueden consultar productos como zapatillas, raquetas y mochilas. Cada artículo tendrá información sobre sus características y su precio. El objetivo es facilitar la búsqueda del material adecuado para cada deporte.

### 3. ¿Qué problema resuelve tu sitio y por qué merece existir?

La web ayuda a encontrar material deportivo sin tener que visitar distintas tiendas físicas. Reúne productos e información en un mismo lugar para facilitar su comparación. Merece existir porque hace más cómoda la búsqueda de equipamiento para practicar deporte.

### 4. ¿Cuál es el objetivo principal y cuáles son dos objetivos secundarios?

El objetivo principal es mostrar y comercializar material deportivo a través de Internet. Como objetivos secundarios, quiero proporcionar información clara sobre los productos y animar a las personas a practicar deporte.

### 5. ¿Qué quieres que haga el visitante en los primeros 30 segundos y qué acción final esperas?

Quiero que el visitante entienda rápidamente que la web es una tienda deportiva y que vea algunos productos destacados. Después espero que entre en el catálogo, consulte un producto y, cuando la tienda tenga esa funcionalidad implementada, pueda iniciar una compra o contactar con nosotros.

### 6. ¿Qué te diferencia de otras webs? Cita dos webs similares y qué mejorarías.

Veltix Manager busca ofrecer una navegación sencilla, descripciones claras y una presentación ordenada de los productos. Dos webs similares son [Decathlon](https://www.decathlon.es/) y [Deporvillage](https://www.deporvillage.com/). Como idea de mejora, intentaría que encontrar los productos y consultar sus características fuera rápido y sencillo, sin sobrecargar las páginas.

### 7. ¿Quién es el responsable del sitio y cómo se presenta?

El responsable será el creador del proyecto Veltix Manager, realizado como actividad académica de ASIX. En la web aparecerá una sección de contacto y, si corresponde, información sobre la autoría y el carácter académico del proyecto.

### 8. ¿Qué tono de comunicación usarás y por qué?

Usaré un tono cercano, claro y profesional. La web está dirigida tanto a deportistas con experiencia como a personas que empiezan. Por eso, explicaré las características de los productos con palabras fáciles de entender.

# Bloque B. Público objetivo

### 9. Describe a tu usuario tipo.

Mi usuario tipo será una persona ficticia de 25 años que trabaja o estudia y practica deporte en su tiempo libre. Tiene conocimientos básicos de material deportivo y utiliza principalmente el móvil para consultar productos, comparar precios y encontrar equipamiento.

### 10. Describe un segundo perfil de usuario.

El segundo perfil será una persona de 40 años que practica deporte con frecuencia y conoce mejor las características técnicas del material. Utilizará la web para comparar productos, revisar especificaciones y elegir el equipamiento que mejor se adapte a sus necesidades.

### 11. ¿Qué cinco dudas puede tener el usuario al entrar?

1. ¿Qué productos deportivos ofrece la tienda?
2. ¿Cuánto cuesta cada producto?
3. ¿Qué características tiene cada artículo?
4. ¿Qué material es adecuado para mi deporte?
5. ¿Cómo puedo contactar con la tienda para resolver una duda?

### 12. ¿Qué necesidades de accesibilidad debes considerar?

Utilizaré textos fáciles de leer, colores con buen contraste e imágenes con atributos `alt`. La web deberá poder recorrerse con el teclado y tendrá títulos ordenados y enlaces descriptivos. También procuraré que se adapte a pantallas pequeñas.

### 13. ¿En qué idiomas estará la web y qué implica para `lang`?

La primera versión estará en español. El elemento HTML principal tendrá el atributo `lang="es"` para indicar el idioma del contenido al navegador y a las tecnologías de asistencia. Si en el futuro añado valenciano o inglés, marcaré correctamente el idioma de esos contenidos.

### 14. ¿Se utilizará más desde móvil o desde ordenador?

La web estará preparada para ambos dispositivos, aunque daré prioridad a una buena experiencia desde el móvil. Los productos se mostrarán en columnas adaptables, los botones tendrán un tamaño cómodo y el menú podrá organizarse verticalmente en pantallas pequeñas.

# Bloque C. Contenidos y las 10 páginas

### 15. Lista las 10 páginas con nombre de archivo, título y objetivo.

La estructura prevista será:

| Archivo | Título visible | Objetivo |
|---|---|---|
| `index.html` | Inicio | Presentar la tienda y destacar productos. |
| `productos.html` | Catálogo de productos | Mostrar todos los artículos disponibles. |
| `detalle.html` | Detalle del producto | Explicar las características de un producto. |
| `categorias.html` | Categorías deportivas | Agrupar los productos por tipo. |
| `calzado.html` | Calzado deportivo | Mostrar zapatillas y otros tipos de calzado. |
| `ropa.html` | Ropa deportiva | Presentar prendas para practicar deporte. |
| `accesorios.html` | Accesorios deportivos | Mostrar mochilas, raquetas y otros accesorios. |
| `ofertas.html` | Ofertas | Destacar los productos rebajados, si los hay. |
| `faq.html` | Preguntas frecuentes | Resolver las dudas habituales. |
| `contacto.html` | Contacto | Mostrar los datos de contacto y un formulario. |

Actualmente tengo cuatro páginas creadas; las demás quedan planificadas para ampliar el sitio. Normalizaré los nombres de los archivos y los enlaces para que coincidan.

### 16. ¿Qué información concreta contiene cada página y qué recursos incluye?

Inicio tendrá una presentación de la tienda, una imagen principal y productos destacados. Catálogo mostrará los artículos con imágenes, nombres y precios; la ficha detallará un producto; las categorías, el calzado, la ropa y los accesorios organizarán los artículos por tipo. Ofertas mostrará las promociones disponibles, Preguntas frecuentes resolverá dudas y Contacto tendrá los datos de contacto y un formulario. La tabla comparativa se incorporará en el catálogo o en una página específica si resulta necesario.

### 17. ¿Cuál es la entidad central del proyecto y qué datos tendrá su ficha?

La entidad central es el **producto deportivo**. Su ficha tendrá nombre, categoría, descripción, precio, imagen y características técnicas. Cuando se disponga de esa información, también incluirá marca, tallas, colores y disponibilidad.

### 18. ¿Qué páginas son de listado y cuáles de detalle? ¿Cómo se enlazan?

Inicio, Productos, Categorías, Calzado, Ropa, Accesorios y Ofertas serán páginas de listado o selección de artículos. Detalle será la página que explique un producto concreto. Los listados enlazarán con su ficha mediante enlaces como «Ver detalles».

### 19. ¿Qué contenido se repetirá en varias páginas?

Todas las páginas compartirán la cabecera, el nombre o logotipo, el menú de navegación y el pie de página. El pie podrá incluir el contacto, la autoría y enlaces secundarios. Así, el usuario podrá moverse por la tienda sin tener que aprender una navegación diferente en cada página.

### 20. ¿Qué textos redactarás tú y cuáles necesitan fuentes externas?

Redactaré la presentación, las descripciones propias y las preguntas frecuentes. Para especificaciones técnicas de productos reales consultaré las páginas oficiales de los fabricantes y comprobaré la información. Anotaré las fuentes utilizadas y respetaré las licencias de los textos y las imágenes.

### 21. ¿De dónde obtendrás las imágenes y cómo las citarás?

Utilizaré imágenes propias o imágenes con licencia que permita su uso. También podría generar imágenes con IA si la actividad lo permite. Registraré la procedencia y la licencia de cada imagen cuando corresponda, y añadiré un texto alternativo adecuado en el atributo `alt`.

### 22. ¿Qué contenido será estático y cuál será dinámico o estará en JSON?

Los textos de presentación, el menú y la información de contacto serán principalmente estáticos. Los datos de los productos, como el nombre, el precio y la categoría, podrán guardarse en un archivo `productos.json` para mostrarlos de forma organizada. En esta primera versión, la carga dinámica con JavaScript quedará pendiente hasta implementarla y probarla.

### 23. ¿Qué información debe estar siempre visible?

El menú, el nombre de la tienda y el acceso al catálogo estarán disponibles desde todas las páginas. El pie incluirá una forma de contacto y la autoría del proyecto. Los precios y las características aparecerán en las páginas de los productos correspondientes.

### 24. Haz un esquema de `h1`, `h2` y `h3` de al menos dos páginas.

**Página de inicio**

- `h1`: Bienvenido a Veltix Manager
  - `h2`: Productos destacados
    - `h3`: Zapatillas deportivas
    - `h3`: Raqueta de pádel
  - `h2`: ¿Por qué elegir nuestra tienda?
  - `h2`: Contacta con nosotros

**Página de productos**

- `h1`: Catálogo de productos deportivos
  - `h2`: Calzado
    - `h3`: Zapatillas deportivas
  - `h2`: Accesorios
    - `h3`: Raqueta de pádel
    - `h3`: Mochila deportiva
  - `h2`: Comparativa de productos

# Bloque D. Menú de navegación

### 25. Escribe el menú principal definitivo.

El menú principal tendrá siete enlaces:

1. Inicio → `index.html`
2. Productos → `productos.html`
3. Categorías → `categorias.html`
4. Ofertas → `ofertas.html`
5. Consejos deportivos → `consejos.html`
6. Preguntas frecuentes → `faq.html`
7. Contacto → `contacto.html`

La página `consejos.html` queda como una ampliación prevista. El menú definitivo deberá coincidir con las páginas creadas y sus nombres reales.

### 26. ¿Por qué has elegido ese orden?

El orden sigue el recorrido habitual del usuario. Primero puede conocer la tienda, después consultar los productos y las categorías, revisar las ofertas, leer consejos, resolver dudas y finalmente contactar con la tienda.

### 27. ¿Habrá submenús o menús secundarios?

Inicialmente utilizaré un menú principal sencillo, sin submenús, para que la navegación sea fácil. Dentro de Categorías habrá enlaces a Calzado, Ropa y Accesorios. Así, el usuario podrá acceder a cada grupo de productos sin complicar la cabecera.

### 28. ¿Cómo sabrá el usuario en qué página está?

Cada página tendrá un título visible que explique dónde se encuentra. Además, el enlace correspondiente del menú utilizará `aria-current="page"` y un estilo visual diferente. En páginas con varios niveles podría incorporar migas de pan.

### 29. ¿Cómo podrá volver al inicio desde cualquier página?

El nombre o logotipo de Veltix Manager será un enlace a `index.html`. También habrá un enlace «Inicio» en el menú de navegación, de manera que el usuario pueda volver fácilmente a la página principal.

### 30. ¿Qué elementos tendrá el pie de página?

El pie de página incluirá el nombre de Veltix Manager, un enlace a Contacto, información sobre la autoría y enlaces a las páginas secundarias que se incorporen. Si se añade un canal RSS, también se podrá enlazar desde esta zona.

### 31. ¿Cómo se comportará el menú en móvil?

En pantallas grandes el menú se mostrará en una línea horizontal si cabe correctamente. En móvil se adaptará a una disposición vertical o desplegable, con botones y enlaces fáciles de pulsar. Comprobaré que se pueda utilizar con el teclado y que no se salga de la pantalla.

### 32. ¿Cómo se podrá usar el menú solo con teclado?

Los enlaces deberán poder seleccionarse con la tecla Tab y activarse con Enter. El foco tendrá un estilo visible y añadiré un enlace «Saltar al contenido» al principio de cada página. Evitaré depender exclusivamente del ratón.

### 33. Dibuja el mapa del sitio en forma de árbol.

```text
Veltix Manager
├── Inicio
├── Productos
│   └── Detalle del producto
├── Categorías
│   ├── Calzado deportivo
│   ├── Ropa deportiva
│   └── Accesorios deportivos
├── Ofertas
├── Consejos deportivos
├── Preguntas frecuentes
└── Contacto
```

El detalle del producto estará enlazado desde los listados. El mapa representa la estructura prevista, que se irá implementando a medida que se creen las páginas.

### 34. ¿Las etiquetas del menú son comprensibles para alguien ajeno al tema?

Sí, porque utilizaré palabras habituales como «Inicio», «Productos», «Ofertas» y «Contacto». Pediré a una persona que lea las etiquetas y explique a dónde cree que lleva cada enlace. Anotaré sus comentarios y cambiaré cualquier nombre que resulte confuso.

### 35. ¿Cuántos clics hacen falta para llegar a cualquier página?

Desde Inicio, las páginas principales estarán a un clic mediante el menú. Las subcategorías y las fichas de producto deberían alcanzarse en dos o tres clics. Comprobaré los enlaces para evitar páginas aisladas o que necesiten más de tres clics.

# Bloque E. Funcionalidades

### 36. Enumera las funcionalidades imprescindibles, deseables y opcionales con MoSCoW.

**Imprescindibles (Must have):**
- Navegar entre las páginas.
- Ver el catálogo y los precios.
- Consultar la ficha de un producto.
- Mostrar una tabla accesible.
- Mostrar los datos de contacto.

**Deseables (Should have):**
- Filtrar productos por categoría.
- Tener un formulario de contacto con validación.
- Cargar productos desde JSON.

**Opcionales (Could have):**
- Incorporar RSS con novedades.
- Añadir una galería multimedia.
- Mostrar una comparativa ampliada de productos.

No se considera imprescindible una función que no pueda realizarse de forma fiable dentro del tiempo disponible.

### 37. Para cada funcionalidad indica qué hace, dónde aparece, qué datos necesita y qué tecnología usa.

| Funcionalidad | Página | Datos necesarios | Tecnología |
|---|---|---|---|
| Navegación | Todas | Rutas de las páginas | HTML |
| Catálogo | Productos | Nombre, imagen, precio y categoría | HTML y CSS |
| Ficha de producto | Detalle | Descripción y características | HTML |
| Tabla comparativa | Productos | Productos y características | HTML |
| Filtro por categoría | Productos | Categorías de los artículos | JavaScript |
| Formulario de contacto | Contacto | Nombre, correo y mensaje | HTML y JavaScript |
| Carga de productos | Productos | Registros de productos | JSON y JavaScript |
| Novedades | Inicio o pie | Títulos y fechas | RSS/XML |

Las funcionalidades dinámicas se implementarán y probarán progresivamente.

### 38. ¿Qué tipo de formulario tendrá la web? Indica los campos y las validaciones.

Será un formulario de contacto con estos campos:

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Nombre | `text` | Sí | No puede estar vacío. |
| Correo electrónico | `email` | Sí | Debe tener un formato de correo válido. |
| Motivo de la consulta | `select` | Sí | Debe elegir una opción. |
| Mensaje | `textarea` | Sí | No puede estar vacío. |
| Aceptación de privacidad, si procede | `checkbox` | Según el tratamiento | Debe marcarse cuando sea necesario. |

En esta versión académica, el formulario podrá validar los campos en el navegador. Para enviar mensajes realmente sería necesario configurar un servicio o servidor.

### 39. ¿Qué mensajes verá el usuario si falta un dato o se envía correctamente?

Si falta un campo obligatorio, aparecerá el mensaje: «Por favor, completa este campo». Si el correo no es válido, se mostrará: «Introduce una dirección de correo electrónico válida». Cuando la validación termine correctamente, aparecerá: «Los datos se han validado correctamente». Este último mensaje no significa que el mensaje se haya enviado a la tienda si no existe un sistema de envío conectado.

### 40. ¿Qué interacción implementarás con JavaScript?

Implementaré un filtro de productos por categoría. El usuario elegirá una categoría, como Calzado o Accesorios, y la página mostrará únicamente los artículos que coincidan. Si vuelve a seleccionar «Todos», aparecerá de nuevo el catálogo completo.

### 41. ¿Qué información se cargará desde JSON? Escribe dos registros.

El archivo `productos.json` almacenará los datos principales de los artículos. Por ejemplo:

```json
[
  {
    "id": 1,
    "nombre": "Zapatillas deportivas",
    "categoria": "Calzado",
    "precio": 59.99,
    "descripcion": "Zapatillas para actividad deportiva",
    "imagen": "img/Zapatillas.jpg"
  },
  {
    "id": 2,
    "nombre": "Raqueta de pádel",
    "categoria": "Accesorios",
    "precio": 39.99,
    "descripcion": "Raqueta para jugar al pádel",
    "imagen": "img/raqueta.jpg"
  }
]
```

Los precios son ejemplos para la estructura de datos y deberán sustituirse por los precios reales del proyecto. También habrá que comprobar que las rutas de las imágenes existan.

### 42. ¿Qué relación real representará la tabla? Define columnas, filas y cabeceras.

La tabla comparará las características de distintos productos deportivos. Las columnas serán «Producto», «Categoría», «Precio» y «Uso recomendado». Cada fila representará un producto del catálogo. La tabla tendrá un título con `caption`, cabeceras con `th` y las relaciones entre cabeceras y celdas correctamente indicadas.

### 43. ¿Qué datos tendrán una versión XML? Escribe dos consultas XPath.

El XML podrá almacenar una lista de productos con su nombre, categoría y precio. Por ejemplo:

```xml
<productos>
  <producto>
    <nombre>Zapatillas deportivas</nombre>
    <categoria>Calzado</categoria>
    <precio>59.99</precio>
  </producto>
  <producto>
    <nombre>Raqueta de pádel</nombre>
    <categoria>Accesorios</categoria>
    <precio>39.99</precio>
  </producto>
</productos>
```

Dos consultas XPath útiles serían:

- `//producto[nombre='Zapatillas deportivas']` — busca el producto por su nombre.
- `//producto[categoria='Calzado']/nombre` — obtiene los nombres de los productos de calzado.

### 44. ¿Qué tres novedades iniciales publicará el canal RSS y con qué frecuencia?

El canal RSS podría publicar estas tres novedades iniciales:

1. Presentación de nuevos productos deportivos.
2. Incorporación de una nueva categoría de material.
3. Publicación de consejos para elegir equipamiento.

La frecuencia prevista será mensual o cuando haya una novedad importante. El canal se añadirá si da tiempo a implementarlo correctamente.

### 45. ¿Incluirás vídeo, audio, mapa o galería? ¿Qué alternativa textual ofrecerás?

La web incluirá imágenes de productos porque ayudan a conocer visualmente el material. Si incorporo una galería, cada imagen tendrá un texto alternativo que describa lo importante de ella. No añadiré vídeos o audios decorativos que no aporten información útil; si los hubiera, ofrecería una alternativa textual o subtítulos.

### 46. ¿Qué funcionalidades descartarás por no ser viables durante el curso?

Dejaré fuera, inicialmente, los pagos online reales, las cuentas de usuario, la gestión de pedidos y el control de inventario en tiempo real. Estas funciones necesitan un servidor, una base de datos y medidas de seguridad que van más allá del mini-sitio HTML básico. Me centraré primero en el catálogo, las fichas, la navegación y las funciones sencillas.

### 47. Escribe historias de usuario para las funcionalidades imprescindibles.

- Como visitante, quiero navegar entre las páginas para encontrar fácilmente la información.
- Como cliente, quiero consultar los productos y sus precios para decidir cuál me interesa.
- Como cliente, quiero ver la ficha de un producto para conocer sus características.
- Como visitante, quiero comparar varios artículos para entender sus diferencias.
- Como usuario, quiero encontrar los datos de contacto para resolver mis dudas.

### 48. Escribe criterios de aceptación comprobables para tres funcionalidades.

**Catálogo:** al abrir Productos, se muestran los artículos con nombre, precio y enlace a su ficha.

**Filtro:** al seleccionar una categoría, solo aparecen productos de esa categoría; al seleccionar «Todos», vuelven a mostrarse todos los artículos.

**Formulario:** si se intenta validar el formulario dejando vacío un campo obligatorio, se indica que falta completarlo. Si todos los campos son válidos, aparece un mensaje de validación correcta. El envío real solo se considerará completado si se conecta y prueba un servicio de envío.

# Bloque F. Diseño visual y experiencia

### 49. Propón una paleta de 4–5 colores con códigos hexadecimales.

Utilizaré una paleta deportiva, sencilla y fácil de leer:

| Color | Código | Uso |
|---|---|---|
| Azul oscuro | `#102A43` | Texto y encabezados |
| Blanco | `#FFFFFF` | Fondo principal |
| Verde | `#2F855A` | Botones y detalles |
| Amarillo | `#F6C343` | Destacados y ofertas |
| Gris claro | `#E8F1F5` | Fondos secundarios |

El texto normal se mostrará preferentemente en azul oscuro sobre blanco. Antes de entregar, comprobaré las combinaciones con una herramienta de contraste y ajustaré los colores si no cumplen el nivel requerido.

### 50. ¿Qué tipografías usarás y qué tamaños tendrán los textos?

Utilizaré Arial como tipografía principal y una tipografía sans serif de respaldo. Los tamaños orientativos serán: `h1` de 32 px, `h2` de 26 px, texto normal de 16 px y menú de 16 px. Los tamaños se adaptarán a las pantallas pequeñas cuando sea necesario.

### 51. Comprueba el contraste y anota la proporción.

La combinación principal será texto azul oscuro `#102A43` sobre fondo blanco `#FFFFFF`, que tiene un contraste aproximado de **14:1**. Supera el mínimo de 4,5:1 exigido para texto normal por WCAG AA. También comprobaré los botones, enlaces y textos sobre el fondo amarillo antes de finalizar.

### 52. ¿Qué emociones transmite el diseño? Añade tres referencias visuales.

El diseño quiere transmitir energía, confianza, actividad y sencillez.

- **Decathlon:** tomaré como referencia la organización de los productos por categorías.
- **Deporvillage:** observaré cómo presenta el equipamiento y sus características.
- **Nike:** me fijaré en el uso de imágenes deportivas y en la presentación visual de los productos.

Las utilizaré como inspiración, sin copiar su contenido, sus imágenes ni su diseño exacto.

### 53. Describe un wireframe de inicio para móvil y ordenador.

**Versión móvil:**

```text
┌──────────────────────┐
│ Veltix Manager       │
│ Menú                 │
├──────────────────────┤
│ Imagen principal     │
│ Bienvenido           │
│ [Ver productos]      │
├──────────────────────┤
│ Productos destacados │
│ [Producto 1]         │
│ [Producto 2]         │
│ [Producto 3]         │
├──────────────────────┤
│ Contacto y pie       │
└──────────────────────┘
```

**Versión ordenador:**

```text
┌────────────────────────────────────┐
│ Logo     Menú principal            │
├────────────────────────────────────┤
│ Imagen principal   Texto y botón   │
├────────────────────────────────────┤
│ Productos destacados               │
│ [Producto 1] [Producto 2] [Prod.3] │
├────────────────────────────────────┤
│ Información de la tienda           │
├────────────────────────────────────┤
│ Contacto y pie de página            │
└────────────────────────────────────┘
```

### 54. ¿Cómo se verán los botones y enlaces en sus distintos estados?

En estado normal, los botones tendrán un color de fondo verde y texto con contraste suficiente. Al pasar el ratón, cambiará ligeramente el color para indicar que son interactivos. Al utilizar el teclado, mostrarán un borde de foco claramente visible. Los enlaces también tendrán un estilo que permita reconocerlos sin depender únicamente del color.

### 55. ¿Cómo mantendrás la coherencia visual entre las 10 páginas?

Utilizaré una hoja de estilos común, por ejemplo `css/estilos.css`, para definir los colores, las tipografías, los botones y la distribución. Todas las páginas compartirán cabecera, menú y pie de página. Así será más fácil modificar el diseño sin tener que repetir los mismos cambios en cada archivo.

# Bloque G. Organización técnica y planificación

### 56. Dibuja el árbol de carpetas definitivo y explica los nombres.

La estructura propuesta será:

```text
veltix-manager/
├── index.html
├── productos.html
├── detalle.html
├── categorias.html
├── calzado.html
├── ropa.html
├── accesorios.html
├── ofertas.html
├── consejos.html
├── faq.html
├── contacto.html
├── css/
│   └── estilos.css
├── js/
│   └── productos.js
├── data/
│   ├── productos.json
│   └── productos.xml
├── img/
├── docs/
│   └── memoria-proyecto.md
├── evidencias/
│   └── ia/
└── README.md
```

Esta estructura es una propuesta para ordenar el proyecto. Actualmente ya tengo algunos HTML, una carpeta de imágenes y documentación, por lo que adaptaré las carpetas a los archivos reales antes de entregar.

### 57. ¿Qué convenciones seguirás para nombrar archivos y rutas?

Utilizaré nombres en minúsculas, sin espacios ni tildes, y separaré palabras con guiones cuando sea necesario. Usaré rutas relativas como `css/estilos.css` o `img/Zapatillas.jpg`. Mantendré los nombres de archivos y las rutas de los enlaces exactamente iguales para evitar errores.

### 58. Elabora un calendario por quincenas.

| Periodo | Trabajo previsto |
|---|---|
| Quincena 2 | Crear el mini-sitio inicial con inicio, catálogo, detalle y contacto. |
| Quincena 3 | Completar la memoria, el menú, las funcionalidades, la tabla y la revisión de accesibilidad. |
| Quincena 4 | Ampliar las páginas y mejorar el diseño responsive. |
| Quincena 5 | Implementar interacciones JavaScript y organizar los datos en JSON/XML. |
| Quincena 6 | Completar funcionalidades adicionales, revisar enlaces y validar HTML/CSS. |
| Últimas quincenas | Corregir errores, completar evidencias, actualizar README y preparar la entrega final. |

Este calendario es orientativo y se adaptará a las fechas y tareas que marque el profesor.

### 59. ¿Qué riesgos existen y cómo los reducirás?

Los riesgos principales son la falta de tiempo, los errores en los enlaces, las rutas incorrectas de imágenes y las funciones que no pueda terminar. Para reducirlos, priorizaré las páginas imprescindibles, probaré los cambios poco a poco y guardaré copias del proyecto. Si una función avanzada resulta demasiado complicada, la dejaré documentada como mejora futura.

### 60. ¿Cómo harás copias de seguridad y controlarás las versiones?

Guardaré una copia de seguridad de la carpeta del proyecto y, si utilizo Git, registraré los cambios con commits descriptivos. Por ejemplo: `Añadir tabla comparativa de productos` o `Corregir enlaces del menú`. Así podré localizar los cambios y recuperar una versión anterior si aparece un error.

### 61. ¿Cómo comprobarás la calidad de la web?

Utilizaré el validador HTML del W3C para encontrar errores de estructura. Revisaré los enlaces, comprobaré que las imágenes se cargan y probaré las páginas en móvil y ordenador. También comprobaré el uso del teclado, los textos alternativos, el contraste y los mensajes del formulario.

### 62. ¿Qué cuestiones legales y éticas afectan al sitio?

Respetaré los derechos de autor de las imágenes y los textos, citaré las fuentes utilizadas y no presentaré como propios contenidos de terceros. Si el formulario recoge datos personales, explicaré para qué se utilizarían y no almacenaré datos reales innecesarios en el proyecto académico. También registraré el uso de IA y revisaré sus resultados antes de incorporarlos.

### 63. Relaciona la rúbrica con los elementos de tu web.

| Criterio | Elemento del proyecto |
|---|---|
| Estructura HTML | Todas las páginas y su organización semántica. |
| Navegación | Menú principal y enlaces internos. |
| Contenidos | Catálogo, categorías y fichas de producto. |
| Tablas | Tabla comparativa con cabeceras accesibles. |
| Formularios | Página de contacto y validación de campos. |
| JSON/XML/RSS | Datos de productos y canal de novedades, si se implementan. |
| Accesibilidad | `alt`, contraste, teclado y estructura de títulos. |
| Uso de IA | Registro de prompts, capturas y reflexiones. |
| Documentación | Memoria del proyecto y README. |
| Organización | Carpetas, nombres de archivos y evidencias. |

# Bloque H. Reflexión y autoevaluación

### 64. ¿Qué parte está menos clara o te preocupa más?

La parte que más trabajo puede requerir es implementar las funcionalidades dinámicas y comprobar que todos los enlaces funcionen. También necesito asegurarme de que la memoria coincide con lo que realmente tiene la web. Validaré las dudas técnicas con el manual o el profesor antes de dar la actividad por terminada.

### 65. ¿Qué cambiarías si la web tuviera 100 veces más contenido o visitantes?

Organizaría los productos en categorías más detalladas y permitiría buscar y filtrar por precio, marca o deporte. Si el catálogo creciera mucho, utilizaría una base de datos y un servidor para gestionar los productos de forma eficiente. También reforzaría la seguridad y las pruebas de rendimiento.

### 66. Explica en cinco líneas cómo funciona la página de inicio desde el punto de vista del navegador.

1. El navegador recibe el archivo HTML y crea la estructura de la página.
2. El HTML indica los títulos, textos, enlaces e imágenes que deben aparecer.
3. El CSS define los colores, tamaños y distribución de los elementos.
4. El navegador carga las imágenes desde las rutas indicadas en el HTML.
5. Si añado JavaScript, el navegador lo ejecutará para realizar interacciones, como filtrar los productos.

### 67. Resume la web en un elevator pitch de 60 segundos.

Veltix Manager es una tienda web de material deportivo diseñada para facilitar la búsqueda de equipamiento. En ella, los usuarios pueden consultar productos como zapatillas, raquetas y mochilas, conocer sus características y comparar las opciones disponibles. El proyecto busca ofrecer una página clara, sencilla y accesible tanto desde el móvil como desde el ordenador. También pretende ayudar a los usuarios a elegir el material que mejor se adapte a su actividad deportiva. En definitiva, Veltix Manager quiere hacer que encontrar equipamiento deportivo sea más fácil y cómodo.

---

## Conclusión

Veltix Manager es un proyecto web de una tienda deportiva cuyo objetivo es presentar productos de forma organizada y accesible. La primera versión contiene las páginas básicas y se ampliará con nuevas secciones, una tabla comparativa, un formulario mejorado y funcionalidades dinámicas. Durante el desarrollo comprobaré el funcionamiento de los enlaces, la accesibilidad y la calidad del código.

**Nota de seguimiento:** las funcionalidades y páginas descritas como futuras deberán implementarse antes de afirmar que están terminadas. Las actividades con Gemini y GitHub Copilot también deberán realizarse y documentarse con evidencias reales.