# Pruebas de los tokens

Pruebas hechas en Chromium el 20 de noviembre de 2026 sobre las páginas reales del proyecto. El cambio de variables se hizo con `style.setProperty` sobre `:root`, que equivale a editar la variable en el panel «Styles» de DevTools. **Falta repetirlo tú en DevTools y hacer tu captura.**

## Prueba 1: cambiar `--color-primary` (de `#102A43` a `#7a1fa2`)
| Componente | Propiedad | Antes | Después |
|---|---|---|---|
| `productos: header` | `backgroundColor` | rgb(16, 42, 67) | rgb(122, 31, 162) |
| `productos: thead th` | `backgroundColor` | rgb(16, 42, 67) | rgb(122, 31, 162) |
| `formulario: header` | `backgroundColor` | rgb(16, 42, 67) | rgb(122, 31, 162) |
| `formulario: button[type=reset]` | `backgroundColor` | rgb(16, 42, 67) | rgb(122, 31, 162) |

Cambian la cabecera, el encabezado de las tablas y el botón Limpiar (3 componentes distintos, en 2 páginas). Capturas: `evidencias/tokens/devtools_color_antes.png` y `devtools_color_despues.png`.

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
| Texto secundario sobre tarjeta | `#486581` sobre `#E8F1F5` | 5.31:1 | 4.5:1 | Cumple |
| Cabecera y encabezado de tabla | `#FFFFFF` sobre `#102A43` | 14.64:1 | 4.5:1 | Cumple |
| Botón | `#FFFFFF` sobre `#2F855A` | 4.54:1 | 4.5:1 | Cumple |
| Menú (hover) | `#FFFFFF` sobre `#276749` | 6.73:1 | 4.5:1 | Cumple |
| Menú actual, oferta, tabla y saltar | `#102A43` sobre `#F6C343` | 8.93:1 | 4.5:1 | Cumple |
| Botón Limpiar | `#FFFFFF` sobre `#102A43` | 14.64:1 | 4.5:1 | Cumple |
| Enlaces | `#276749` sobre `#FFFFFF` | 6.73:1 | 4.5:1 | Cumple |
| Enlaces sobre tarjeta | `#276749` sobre `#E8F1F5` | 5.87:1 | 4.5:1 | Cumple |
| Eslogan sobre cabecera | `#F6C343` sobre `#102A43` | 8.93:1 | 4.5:1 | Cumple |
| Mensaje de error | `#B91C1C` sobre `#FFFFFF` | 6.47:1 | 4.5:1 | Cumple |
| Borde de campo (no texto) | `#486581` sobre `#FFFFFF` | 6.08:1 | 3.0:1 | Cumple |
| Foco sobre fondo (no texto) | `#D97706` sobre `#FFFFFF` | 3.19:1 | 3.0:1 | Cumple |
| Foco sobre cabecera (no texto) | `#D97706` sobre `#102A43` | 4.6:1 | 3.0:1 | Cumple |
| Borde campo válido (no texto) | `#2F855A` sobre `#FFFFFF` | 4.54:1 | 3.0:1 | Cumple |
| Borde campo inválido (no texto) | `#B91C1C` sobre `#FFFFFF` | 6.47:1 | 3.0:1 | Cumple |

## Prueba 4 (transferencia): token de sombra
Añadí `--shadow: 0 2px 6px rgba(0, 0, 0, 0.25);` y lo apliqué con `box-shadow: var(--shadow)` a las tarjetas, los botones, las etiquetas de oferta y las tablas:

| Componente | Sombra calculada |
|---|---|
| `.producto` | rgba(0, 0, 0, 0.25) 0px 2px 6px 0px |
| `table` | rgba(0, 0, 0, 0.25) 0px 2px 6px 0px |

Captura: `evidencias/tokens/transferencia_sombra.png`.

## Prueba 5 (cierre): modo oscuro
Prototipo con `@media (prefers-color-scheme: dark)` que solo redefine los tokens de color. El fondo del `body` pasó a `rgb(16, 24, 32)` sin tocar ningún componente. Contrastes con la paleta oscura:

| Uso | Contraste | Mínimo | Resultado |
|---|---|---|---|
| Texto normal | 15.14:1 | 4.5:1 | Cumple |
| Texto sobre tarjeta | 12.84:1 | 4.5:1 | Cumple |
| Texto secundario / ayudas | 8.66:1 | 4.5:1 | Cumple |
| Texto secundario sobre tarjeta | 7.34:1 | 4.5:1 | Cumple |
| Cabecera y encabezado de tabla | 17.41:1 | 4.5:1 | Cumple |
| Botón | 4.54:1 | 4.5:1 | Cumple |
| Menú (hover) | 1.79:1 | 4.5:1 | **No cumple** |
| Menú actual, oferta, tabla y saltar | 8.93:1 | 4.5:1 | Cumple |
| Botón Limpiar | 17.41:1 | 4.5:1 | Cumple |
| Enlaces | 9.98:1 | 4.5:1 | Cumple |
| Enlaces sobre tarjeta | 8.46:1 | 4.5:1 | Cumple |
| Eslogan sobre cabecera | 10.62:1 | 4.5:1 | Cumple |
| Mensaje de error | 7.89:1 | 4.5:1 | Cumple |
| Borde de campo (no texto) | 8.66:1 | 3.0:1 | Cumple |
| Foco sobre fondo (no texto) | 10.05:1 | 3.0:1 | Cumple |
| Foco sobre cabecera (no texto) | 9.78:1 | 3.0:1 | Cumple |
| Borde campo válido (no texto) | 3.94:1 | 3.0:1 | Cumple |
| Borde campo inválido (no texto) | 7.89:1 | 3.0:1 | Cumple |

El único fallo es el color del texto del menú al pasar el ratón, por el doble papel de `--color-secondary-dark` (ver `decisiones_tokens.md`). Captura: `evidencias/tokens/dark_mode_prueba.png`.

## Prueba 6: móvil
Ninguna de las 11 páginas se desborda horizontalmente a 375 px de ancho.
