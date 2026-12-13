# Actividad 5.1: decisiones de tokens

`css/styles.css` es la hoja de estilos de todo el sitio y empieza por un bloque `:root` con los tokens. Todas las páginas usan la misma hoja, así que cambiar un token cambia todo el sitio.

## Qué tokens y por qué (32 en total)
- **Colores (15):** salen de la paleta del proyecto (azul `#102A43`, verde `#2F855A`, amarillo `#F6C343`, gris `#E8F1F5`). Los nombres dicen el **papel**, no el color (`--color-primary`, no `--color-azul`). Hay pares «fondo / texto encima» (`--color-primary` y `--color-on-primary`, `--color-accent` y `--color-on-accent`, `--color-disabled-bg` y `--color-disabled-text`) para que el texto siempre tenga contraste.
- **Espaciado (4):** `xs`, `sm`, `md`, `lg`, múltiplos de 4 px (4, 8, 16 y 32 px).
- **Tipografía (7):** familia, cinco tamaños (`sm`, `base`, `md`, `lg`, `xl`) e interlineado.
- **Otros (6):** dos radios de borde, el grosor de borde, dos sombras (`--shadow-raised` y `--shadow-pressed`) y la duración de las transiciones (`--transition-base`). Las sombras y la transición se añadieron en la actividad 5.2 para los estados de los componentes.

## Criterio «cada token se usa 3 veces o más»
Conté las veces que aparece `var(--token)` en `styles.css` fuera del bloque `:root` (captura en `evidencias/tokens/uso_tokens.png`):

| Token | Usos |
|---|---|
| `--color-primary` | 3 |
| `--color-secondary` | 7 |
| `--color-secondary-dark` | 10 |
| `--color-accent` | 6 |
| `--color-bg` | 5 |
| `--color-surface` | 6 |
| `--color-text` | 4 |
| `--color-text-muted` | 4 |
| `--color-on-primary` | 6 |
| `--color-on-accent` | 4 |
| `--color-border` | 4 |
| `--color-focus` | 4 |
| `--color-error` | 3 |
| `--color-disabled-bg` | 5 |
| `--color-disabled-text` | 3 |
| `--spacing-xs` | 5 |
| `--spacing-sm` | 13 |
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
| `--border-width` | 6 |
| `--shadow-raised` | 3 |
| `--shadow-pressed` | 3 |
| `--transition-base` | 7 |

Si un token tenía menos de 3 usos, lo apliqué donde de verdad hacía falta o lo eliminé (por ejemplo `--color-link` y `--color-border-strong` repetían otro token).

## Decisiones
- El enunciado propone `--color-primary: #0066cc` y `--color-secondary: #ff6600`. Mantuve la paleta de Veltix, porque es la identidad del proyecto; además el naranja con texto blanco da solo 2,94:1 de contraste.
- Los valores sueltos en píxeles pasaron a la escala de espaciado y los tamaños de letra a `rem`, de modo que respetan el tamaño que el usuario tenga configurado en su navegador.
- El enunciado tiene un `•` donde debe ir el `*` del `box-sizing`.
- `--color-focus` es `#C25E00`. Con el naranja anterior (`#D97706`) el foco daba solo 2,78:1 sobre las tarjetas; con `#C25E00` da entre 3,28:1 y 4,29:1 sobre las cuatro superficies donde aparece.
- La hoja se llama `css/styles.css`, como pide el enunciado.

## Lo que me enseñó el modo oscuro
`--color-secondary-dark` se usa para el color de los enlaces (en oscuro tendría que ser claro) y para el fondo del menú y de los botones al pasar el ratón (tendría que ser oscuro). Habría que separarlo en dos tokens (por ejemplo `--color-link`). No lo he hecho porque cada token debe usarse al menos 3 veces.
