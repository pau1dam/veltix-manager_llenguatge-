# Decisiones de tokens

`css/estilos.css` es la hoja de estilos de todo el sitio y ahora empieza por un bloque `:root` con los tokens. Es la misma hoja para las 11 páginas, así que cambiar un token cambia todo el sitio.

## Qué tokens y por qué
- **Colores (13):** salen de la paleta del proyecto (azul `#102A43`, verde `#2F855A`, amarillo `#F6C343`, gris `#E8F1F5`). Los nombres dicen el **papel**, no el color (`--color-primary`, no `--color-azul`), para poder cambiar la paleta sin renombrar. Hay pares «fondo / texto sobre ese fondo» (`--color-primary` y `--color-on-primary`, `--color-accent` y `--color-on-accent`) para que el texto siempre tenga contraste.
- **Espaciado (4):** `xs`, `sm`, `md`, `lg`, múltiplos de 4 px (4, 8, 16 y 32 px).
- **Tipografía (7):** familia, cinco tamaños (`sm`, `base`, `md`, `lg`, `xl`) e interlineado.
- **Otros (3):** dos radios de borde (`--border-radius` y `--border-radius-lg`) y el grosor de borde.

## Criterio «cada token se usa 3 veces o más»
Conté las veces que aparece `var(--token)` en `estilos.css` fuera del bloque `:root` (captura en `evidencias/tokens/uso_tokens.png`):

| Token | Usos |
|---|---|
| `--color-primary` | 3 |
| `--color-secondary` | 3 |
| `--color-secondary-dark` | 3 |
| `--color-accent` | 6 |
| `--color-bg` | 3 |
| `--color-surface` | 4 |
| `--color-text` | 3 |
| `--color-text-muted` | 4 |
| `--color-on-primary` | 5 |
| `--color-on-accent` | 4 |
| `--color-border` | 3 |
| `--color-focus` | 3 |
| `--color-error` | 3 |
| `--spacing-xs` | 5 |
| `--spacing-sm` | 14 |
| `--spacing-md` | 12 |
| `--spacing-lg` | 3 |
| `--font-family` | 3 |
| `--font-size-sm` | 3 |
| `--font-size-base` | 3 |
| `--font-size-md` | 4 |
| `--font-size-lg` | 3 |
| `--font-size-xl` | 3 |
| `--line-height-base` | 3 |
| `--border-radius` | 4 |
| `--border-radius-lg` | 3 |
| `--border-width` | 4 |

Si un token tenía menos de 3 usos, lo apliqué en un sitio donde de verdad hacía falta (por ejemplo, el color de foco en el borde de los campos) o lo eliminé (quité `--color-link` y `--color-border-strong` porque repetían otro token).

## Cambios que hice al convertir la hoja a tokens
- Los valores sueltos en píxeles (10, 15, 18, 20 px…) pasaron a la escala de espaciado, así que algunos márgenes cambian un poco. A cambio, todo sigue múltiplos de 4 px.
- Los tamaños de letra pasaron a `rem`, de modo que respetan el tamaño que el usuario tenga configurado en su navegador.
- Fusioné los estilos del formulario (que estaban en `estilos2.css`, sin usar en ninguna página) dentro de `estilos.css` y borré `estilos2.css`.
- El enunciado de la práctica propone `--color-primary: #0066cc` y `--color-secondary: #ff6600`. Mantuve la paleta de Veltix, porque es la identidad del proyecto; además el naranja con texto blanco da solo 2,94:1 de contraste.

## Lo que me enseñó el modo oscuro
Al probar un modo oscuro vi que `--color-accent` y `--color-primary` se usaban también para el color del texto encima. Por eso añadí `--color-on-accent` y quité el color de los títulos (ahora heredan `--color-text`). Queda un caso por resolver: `--color-secondary-dark` se usa para el color de los enlaces (en oscuro tendría que ser claro) y para el fondo del menú al pasar el ratón (tendría que ser oscuro). Habría que separarlo en dos tokens (por ejemplo `--color-link`). No lo he hecho porque cada token debe usarse al menos 3 veces.
