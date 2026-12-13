# Actividad 5.2: componentes y estados

## Idea
Cada componente guarda su estado visual en un atributo `data-state`, y el CSS cambia el aspecto según ese valor. El HTML dice *en qué estado está* el componente y el CSS decide *cómo se ve*. La guía visual con todos los estados está en `docs/guia_componentes.html`.

**Importante:** `data-state` solo cambia el aspecto. Un botón deshabilitado necesita además el atributo `disabled`, porque si no se puede seguir enfocando y pulsando con el teclado aunque parezca apagado.

## Matriz: componente → estados → atributo → estilo

| Componente | Estado | Atributo en el HTML | Estilo (tokens) |
|---|---|---|---|
| Botón `.btn` | default | `data-state="default"` | Fondo `--color-secondary`, texto `--color-on-primary`, sin sombra |
| Botón `.btn` | hover | `:hover` real o `data-state="hover"` | Fondo `--color-secondary-dark` y sombra `--shadow-raised` |
| Botón `.btn` | active (pulsado) | `:active` real o `data-state="active"` | Fondo `--color-secondary-dark` y sombra interior `--shadow-pressed` |
| Botón `.btn` | disabled | `data-state="disabled"` + `disabled` | Fondo `--color-disabled-bg`, texto `--color-disabled-text`, cursor `not-allowed`, sin sombra |
| Botón `.btn` | focus (teclado) | `:focus-visible` | Borde de 3 px `--color-focus` con separación de 2 px |
| Botón de contorno | default / hover / active / disabled | igual + `data-variant="outline"` | Fondo `--color-bg`, texto y borde `--color-secondary-dark`; hover y active con fondo `--color-surface` |
| Tarjeta `.card` | default | `data-state="default"` | Fondo `--color-surface`, borde `--color-border` |
| Tarjeta `.card` | hover | `:hover` real o `data-state="hover"` | Borde `--color-secondary` y sombra `--shadow-raised` |
| Tarjeta `.card` | active (seleccionada) | `data-state="active"` | Fondo `--color-bg`, borde `--color-secondary` y sombra `--shadow-pressed` |
| Tarjeta `.card` | disabled (no disponible) | `data-state="disabled"` | Fondo `--color-disabled-bg`, texto `--color-disabled-text`, imagen en gris, cursor `not-allowed` |
| Tarjeta `.card` | focus | `:focus-within` | Borde de 3 px `--color-focus` alrededor de la tarjeta cuando un enlace o botón de dentro tiene el foco |
| Insignia `.badge` | default | `data-state="default"` | Fondo `--color-accent`, texto `--color-on-accent` |
| Insignia `.badge` | active | `data-state="active"` | Fondo `--color-primary`, texto `--color-on-primary` |
| Insignia `.badge` | disabled | `data-state="disabled"` | Fondo `--color-disabled-bg`, texto `--color-disabled-text` y tachado |

La insignia no es interactiva, por eso no tiene hover, active (pulsado) ni foco.

## Decisiones
- **Hover y active con `:hover` y `:active` además de `data-state`:** así los componentes reaccionan al ratón sin JavaScript, y `data-state="hover"` sirve para fijar el aspecto (por ejemplo en la guía o al probar en DevTools). El hover se desactiva solo cuando el componente está en `disabled`.
- **Disabled sin `opacity: 0.5`:** el borrador (`drafts/estados_v1.css`) bajaba la opacidad, y eso hace que el texto pierda contraste. Ahora el estado disabled tiene sus propios colores (`--color-disabled-bg` y `--color-disabled-text`), que dan 4,93:1.
- **`transition` solo en lo que cambia** (fondo, borde y sombra) y no `all`, con la duración en el token `--transition-base`. Si el usuario pide menos movimiento (`prefers-reduced-motion`), las transiciones se quitan.
- **Foco:** `--color-focus` (`#C25E00`) da al menos 3:1 sobre las cuatro superficies donde puede aparecer. Con el naranja que usaba antes, el foco sobre las tarjetas daba 2,78:1.
- **Uso en las páginas reales:** los botones, tarjetas e insignias de todo el sitio usan estos componentes. Por ejemplo, `ofertas.html` incluye una tarjeta `disabled` con su botón deshabilitado, e `index.html` una insignia `active`.
