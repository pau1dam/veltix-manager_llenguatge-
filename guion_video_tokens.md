# Guion del vídeo de tokens de diseño (10-12 minutos)

Ten abiertos el sitio en el navegador (con DevTools), `css/styles.css`, `docs/pruebas_tokens.md` y la carpeta `evidencias/tokens`. Los tiempos suman unos 11 minutos. (Si el vídeo incluye también la actividad 5.2, añade un minuto sobre `docs/guia_componentes.html` y los estados con `data-state`.)

## 1. Introducción (1,5 min)
«Hola, soy [tu nombre]. Esta práctica trata de los tokens de diseño. Un token es una variable CSS que guarda una decisión de diseño: un color, un espacio, un tamaño de letra. En vez de escribir `#102A43` en veinte sitios, lo escribo una vez en `:root` y lo uso con `var()`. Importa porque si mañana cambia el color de la marca, lo cambio en un único lugar y todo el sitio se actualiza de forma coherente.»

## 2. Demostración (3 min)
*(Enseña `styles.css` y varias páginas del sitio.)*
- «Aquí está `:root` con 32 tokens, agrupados en colores, espaciado, tipografía y otros.»
- «Los nombres indican el papel y no el color: `--color-primary`, no `--color-azul`.»
- «El espaciado va en múltiplos de 4 píxeles: 4, 8, 16 y 32.»
- «Los componentes los usan con `var()`. El botón usa `--color-secondary` de fondo, `--spacing-sm` y `--spacing-md` de relleno y `--border-radius` para las esquinas. La tarjeta usa `--color-surface`, `--spacing-md` y `--border-radius-lg`.»
- «La misma hoja sirve para las 11 páginas y para el formulario de registro.»
- «Cada token se usa al menos tres veces. Lo comprobé contando los `var()` (captura `uso_tokens.png`).»

## 3. Reflexión sobre las decisiones (2 min)
- «Partí de los colores que ya tenía el proyecto y les puse nombre por su función.»
- «Hay pares de color: `--color-primary` y `--color-on-primary`, que es el color del texto que va encima. Así el texto siempre se lee.»
- «Cuando un token se usaba menos de tres veces, lo usé donde hacía falta o lo eliminé, como `--color-link`.»
- «El enunciado proponía `#0066cc` y `#ff6600`. Mantuve mi paleta; además el naranja con texto blanco da solo 2,94 a 1 de contraste y el mínimo es 4,5.»
- *(Uso de IA; adapta esta parte a lo que hiciste de verdad.)* «He usado IA para [proponer la estructura de tokens / revisar el contraste / otra cosa]. Lo que comprobé yo fue [lo que hayas verificado]. Lo que cambié respecto a lo que me propuso fue [lo que hayas cambiado].»

## 4. Validación (2 min)
*(En DevTools, panel Elements → `<html>` → Styles → `:root`.)*
- «Cambio `--color-primary` a un morado. Cambian a la vez la cabecera, el encabezado de las tablas y la insignia activa: más de tres componentes con un solo cambio.»
- «Ahora cambio `--spacing-lg` de 2rem a 3rem. Se separan los títulos, el pie y la cabecera.»
- «Contraste: pasé los pares de colores por [WebAIM Contrast Checker; solo si lo has hecho]. El texto normal cumple 4,5 a 1 y los bordes y el foco cumplen 3 a 1.»

## 5. Transferencia: añadir un token de sombra (1,5 min)
*(Escríbelo en directo en `styles.css`.)*
```css
:root {
    --shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
}

.card {
    box-shadow: var(--shadow);
}
.badge {
    box-shadow: var(--shadow);
}
table {
    box-shadow: var(--shadow);
}
```
«Defino el token una vez y lo aplico a las tarjetas, las insignias y las tablas. Si quiero una sombra más suave, cambio solo la variable.»

## 6. Cierre: ¿y si pidieran modo oscuro? (1 min)
«Como los colores son tokens, solo tengo que redefinirlos dentro de una media query, sin tocar los componentes:»
```css
@media (prefers-color-scheme: dark) {
    :root {
        --color-primary: #0b1b2b;
        --color-bg: #101820;
        --color-surface: #1b2733;
        --color-text: #e6edf3;
        --color-text-muted: #a9b6c3;
        --color-border: #4a5d70;
        --color-focus: #ffb347;
        --color-error: #ff8a8a;
        /* ...y el resto de colores */
    }
}
```
«El navegador aplica estos valores si el usuario tiene activado el modo oscuro. Lo probé y todos los contrastes cumplen salvo uno: el texto del menú al pasar el ratón, porque `--color-secondary-dark` hace de color de enlace y de fondo a la vez. La solución sería separarlo en dos tokens. Gracias.»
