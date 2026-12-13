# Actividad 5.2: pruebas de los estados

Pruebas hechas en Chromium el 20 de noviembre de 2026 sobre `docs/guia_componentes.html`. Los cambios de atributo y el recorrido con Tab se hicieron con Playwright, que simula lo mismo que se hace a mano en el navegador. **Falta repetirlo tú en tu navegador (editando `data-state` en DevTools y pulsando Tab) y hacer tus propias capturas.**

## Prueba 1: cambiar `data-state` y ver el cambio visual
Cambié el atributo de un botón por los cuatro valores y leí el estilo calculado:

| `data-state` | Fondo | Sombra | Cursor |
|---|---|---|---|
| `default` | rgb(47, 133, 90) | ninguna | pointer |
| `hover` | rgb(39, 103, 73) | rgba(0, 0, 0, 0.25) 0px 2px 6px 0px | pointer |
| `active` | rgb(39, 103, 73) | rgba(0, 0, 0, 0.3) 0px 2px 4px 0px inset | pointer |
| `disabled` | rgb(217, 226, 236) | ninguna | not-allowed |

Cambian el fondo, la sombra y el cursor. Captura: `evidencias/componentes/cambio_data_state.png`. Vista general de todos los estados: `evidencias/componentes/guia_componentes.png`.

## Prueba 2: el hover real es igual que `data-state="hover"`
Coloqué el ratón sobre un componente en estado `default` y comparé fondo, borde y sombra con el de un componente en `data-state="hover"`:

| Componente | ¿Iguales? |
|---|---|
| botón | Sí |
| botón contorno | Sí |
| tarjeta | Sí |

## Prueba 3: navegar con Tab
Recorrí la guía con Tab: hay 15 elementos que pueden recibir el foco y el recorrido pasó por los 15, en el orden del documento. **Ningún botón deshabilitado recibió el foco** (los 4 botones con `data-state="disabled"` tienen también el atributo `disabled`) y en cada parada había un borde de foco visible (o, en las tarjetas, el borde de la tarjeta).

| Parada | Elemento | Borde de foco (estilo, grosor, color) |
|---|---|---|
| 1 | a «Saltar al contenido» | solid 3px rgb(194, 94, 0) |
| 2 | a «Veltix Manager» | solid 3px rgb(194, 94, 0) |
| 3 | button «Normal» | solid 3px rgb(194, 94, 0) |
| 4 | button «Normal» | solid 3px rgb(194, 94, 0) |
| 5 | button «Hover» | solid 3px rgb(194, 94, 0) |
| 6 | button «Hover» | solid 3px rgb(194, 94, 0) |
| 7 | button «Pulsado» | solid 3px rgb(194, 94, 0) |
| 8 | button «Pulsado» | solid 3px rgb(194, 94, 0) |
| 9 | a «Enlace de la tarjeta» | solid 3px rgb(194, 94, 0) |
| 10 | a «Enlace de la tarjeta» | solid 3px rgb(194, 94, 0) |
| 11 | a «Enlace de la tarjeta» | solid 3px rgb(194, 94, 0) |
| 12 | a «Enlace normal» | solid 3px rgb(194, 94, 0) |
| 13 | button «Botón 1» | solid 3px rgb(194, 94, 0) |
| 14 | button «Botón 2» | solid 3px rgb(194, 94, 0) |
| 15 | button «Botón 3» | solid 3px rgb(194, 94, 0) |

Capturas: `evidencias/componentes/foco_boton.png` y `foco_tarjeta.png`.

## Prueba 4: contraste en todos los estados (WCAG 2.1 AA, mínimo 4,5:1)
Los colores se leyeron del navegador con el estado aplicado y se calculó el contraste con la fórmula oficial de WCAG. **Falta pasarlo por WebAIM Contrast Checker y hacer tu captura.**

| Componente | Estado | Colores | Contraste | Resultado |
|---|---|---|---|---|
| Botón principal | default | `#ffffff` sobre `#2f855a` | 4.54:1 | Cumple |
| Botón contorno | default | `#276749` sobre `#ffffff` | 6.73:1 | Cumple |
| Botón principal | hover | `#ffffff` sobre `#276749` | 6.73:1 | Cumple |
| Botón contorno | hover | `#276749` sobre `#e8f1f5` | 5.87:1 | Cumple |
| Botón principal | active | `#ffffff` sobre `#276749` | 6.73:1 | Cumple |
| Botón contorno | active | `#276749` sobre `#e8f1f5` | 5.87:1 | Cumple |
| Botón principal | disabled | `#52606d` sobre `#d9e2ec` | 4.93:1 | Cumple |
| Botón contorno | disabled | `#52606d` sobre `#d9e2ec` | 4.93:1 | Cumple |
| Tarjeta (texto) | default | `#102a43` sobre `#e8f1f5` | 12.78:1 | Cumple |
| Tarjeta (texto) | hover | `#102a43` sobre `#e8f1f5` | 12.78:1 | Cumple |
| Tarjeta (texto) | active | `#102a43` sobre `#ffffff` | 14.64:1 | Cumple |
| Tarjeta (texto) | disabled | `#52606d` sobre `#d9e2ec` | 4.93:1 | Cumple |
| Insignia | default | `#102a43` sobre `#f6c343` | 8.93:1 | Cumple |
| Insignia | active | `#ffffff` sobre `#102a43` | 14.64:1 | Cumple |
| Insignia | disabled | `#52606d` sobre `#d9e2ec` | 4.93:1 | Cumple |

Captura: `evidencias/componentes/contraste_estados.png`. El estado disabled no está obligado por WCAG a cumplir el contraste, pero lo cumple.

## Prueba 5: movimiento reducido
Con `prefers-reduced-motion: reduce` la duración de las transiciones del botón, la tarjeta y la insignia es `0s`; sin esa preferencia es `0.2s, 0.2s, 0.2s`.

## Prueba 6: integración en las páginas
- `ofertas.html` tiene una tarjeta en estado `disabled` (sí) con su botón realmente deshabilitado (sí).
- Ninguna página ni la guía se desborda horizontalmente a 375 px de ancho.
