# Actividad 5.1: pruebas de los tokens

Pruebas hechas en Chromium el 20 de noviembre de 2026 sobre las páginas del proyecto. El cambio de variables se hizo con `style.setProperty` sobre `:root`, que equivale a editar la variable en el panel «Styles» de DevTools. **Falta repetirlo tú en DevTools y hacer tu captura.**

## Prueba 1: cambiar `--color-primary` (de `#102A43` a `#7a1fa2`)
| Componente | Propiedad | Antes | Después |
|---|---|---|---|
| `productos.html: header` | `backgroundColor` | rgb(16, 42, 67) | rgb(122, 31, 162) |
| `productos.html: thead th` | `backgroundColor` | rgb(16, 42, 67) | rgb(122, 31, 162) |
| `index.html: .badge[data-state=active]` | `backgroundColor` | rgb(16, 42, 67) | rgb(16, 42, 67) |

Cambian 3 componentes: la cabecera, el encabezado de las tablas y la insignia activa. Capturas: `evidencias/tokens/devtools_color_antes.png` y `devtools_color_despues.png`.

## Prueba 2: cambiar `--spacing-lg` (de 2rem a 3rem)
| Componente | Propiedad | Antes | Después |
|---|---|---|---|
| `h2` | `marginTop` | 32px | 48px |
| `footer` | `marginTop` | 32px | 48px |
| `header` | `paddingLeft` | 32px | 48px |

Cambian los títulos `h2`, el pie y la cabecera. Captura: `evidencias/tokens/devtools_espaciado_despues.png`.

## Prueba 3: contraste (WCAG 2.1 AA)
Calculado con la fórmula oficial de WCAG, **no con la web WebAIM; falta pasarlo por WebAIM Contrast Checker y hacer tu captura.** Captura mía: `evidencias/tokens/contraste.png`.

| Uso | Colores | Contraste | Mínimo | Resultado |
|---|---|---|---|---|
| Texto normal | `#102A43` sobre `#FFFFFF` | 14.64:1 | 4.5:1 | Cumple |
| Texto sobre tarjeta | `#102A43` sobre `#E8F1F5` | 12.78:1 | 4.5:1 | Cumple |
| Texto secundario / ayudas | `#486581` sobre `#FFFFFF` | 6.08:1 | 4.5:1 | Cumple |
| Cabecera y encabezado de tabla | `#FFFFFF` sobre `#102A43` | 14.64:1 | 4.5:1 | Cumple |
| Botón (default) | `#FFFFFF` sobre `#2F855A` | 4.54:1 | 4.5:1 | Cumple |
| Botón (hover, active) y menú hover | `#FFFFFF` sobre `#276749` | 6.73:1 | 4.5:1 | Cumple |
| Texto en estado disabled | `#52606D` sobre `#D9E2EC` | 4.93:1 | 4.5:1 | Cumple |
| Insignia default, menú actual, tabla total | `#102A43` sobre `#F6C343` | 8.93:1 | 4.5:1 | Cumple |
| Insignia active | `#FFFFFF` sobre `#102A43` | 14.64:1 | 4.5:1 | Cumple |
| Enlaces | `#276749` sobre `#FFFFFF` | 6.73:1 | 4.5:1 | Cumple |
| Enlaces sobre tarjeta | `#276749` sobre `#E8F1F5` | 5.87:1 | 4.5:1 | Cumple |
| Eslogan sobre cabecera | `#F6C343` sobre `#102A43` | 8.93:1 | 4.5:1 | Cumple |
| Mensaje de error | `#B91C1C` sobre `#FFFFFF` | 6.47:1 | 4.5:1 | Cumple |
| Borde de campo (no texto) | `#486581` sobre `#FFFFFF` | 6.08:1 | 3.0:1 | Cumple |
| Foco sobre fondo blanco (no texto) | `#C25E00` sobre `#FFFFFF` | 4.29:1 | 3.0:1 | Cumple |
| Foco sobre tarjeta (no texto) | `#C25E00` sobre `#E8F1F5` | 3.75:1 | 3.0:1 | Cumple |
| Foco sobre cabecera (no texto) | `#C25E00` sobre `#102A43` | 3.41:1 | 3.0:1 | Cumple |
| Foco sobre tarjeta disabled (no texto) | `#C25E00` sobre `#D9E2EC` | 3.28:1 | 3.0:1 | Cumple |
| Borde botón contorno (no texto) | `#276749` sobre `#FFFFFF` | 6.73:1 | 3.0:1 | Cumple |
| Borde campo válido (no texto) | `#2F855A` sobre `#FFFFFF` | 4.54:1 | 3.0:1 | Cumple |

## Prueba 4 (transferencia): token de sombra
Añadí `--shadow: 0 2px 6px rgba(0, 0, 0, 0.25);` y lo apliqué a tarjetas, tablas e insignias con `box-shadow: var(--shadow)`:

| Componente | Sombra calculada |
|---|---|
| `.card` | rgba(0, 0, 0, 0) 0px 0px 0px 0px |
| `table` | rgba(0, 0, 0, 0.25) 0px 2px 6px 0px |

Captura: `evidencias/tokens/transferencia_sombra.png`.

## Prueba 5 (cierre): modo oscuro
Prototipo con `@media (prefers-color-scheme: dark)` que solo redefine tokens de color. El fondo del `body` pasó a `rgb(16, 24, 32)` sin tocar ningún componente. Contrastes con la paleta oscura:

| Uso | Contraste | Mínimo | Resultado |
|---|---|---|---|
| Texto normal | 15.14:1 | 4.5:1 | Cumple |
| Texto sobre tarjeta | 12.84:1 | 4.5:1 | Cumple |
| Texto secundario / ayudas | 8.66:1 | 4.5:1 | Cumple |
| Cabecera y encabezado de tabla | 17.41:1 | 4.5:1 | Cumple |
| Botón (default) | 4.54:1 | 4.5:1 | Cumple |
| Botón (hover, active) y menú hover | 1.79:1 | 4.5:1 | **No cumple** |
| Texto en estado disabled | 6.72:1 | 4.5:1 | Cumple |
| Insignia default, menú actual, tabla total | 8.93:1 | 4.5:1 | Cumple |
| Insignia active | 17.41:1 | 4.5:1 | Cumple |
| Enlaces | 9.98:1 | 4.5:1 | Cumple |
| Enlaces sobre tarjeta | 8.46:1 | 4.5:1 | Cumple |
| Eslogan sobre cabecera | 10.62:1 | 4.5:1 | Cumple |
| Mensaje de error | 7.89:1 | 4.5:1 | Cumple |
| Borde de campo (no texto) | 8.66:1 | 3.0:1 | Cumple |
| Foco sobre fondo blanco (no texto) | 10.05:1 | 3.0:1 | Cumple |
| Foco sobre tarjeta (no texto) | 8.52:1 | 3.0:1 | Cumple |
| Foco sobre cabecera (no texto) | 9.78:1 | 3.0:1 | Cumple |
| Foco sobre tarjeta disabled (no texto) | 6.82:1 | 3.0:1 | Cumple |
| Borde botón contorno (no texto) | 9.98:1 | 3.0:1 | Cumple |
| Borde campo válido (no texto) | 3.94:1 | 3.0:1 | Cumple |

El único fallo es el texto del menú y de los botones al pasar el ratón, por el doble papel de `--color-secondary-dark` (ver `decisiones_tokens.md`). Captura: `evidencias/tokens/dark_mode_prueba.png`.

## Prueba 6: móvil
Ninguna página se desborda horizontalmente a 375 px de ancho.
