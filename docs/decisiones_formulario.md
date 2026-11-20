# Decisiones de formulario

## Estructura
- **`fieldset` y `legend` «Datos personales»:** agrupan los campos y un lector de pantalla anuncia el grupo.
- **Un `label` con `for` por cada campo:** al pulsar la etiqueta se activa el campo y el lector sabe qué es.
- **`aria-describedby`:** une cada campo con su ayuda («Formato: +34 666 777 888»), de modo que el lector la lee al entrar en el campo.
- **«(obligatorio)» escrito en la etiqueta:** no dependo solo de un asterisco ni del color.

## Campos
**Email**
- Requisito: obligatorio y con formato válido.
- Decisión: `type="email"` + `required`, en lugar de `type="text"` + `pattern`.
- Razón: es nativo, accesible y en el móvil abre el teclado con la arroba.
- Límite: acepta `a@b`; el servidor debe ser más estricto (caso 11).

**Teléfono**
- Requisito: formato español, `+34 666 777 888`.
- Decisión: `type="tel"` + `pattern` + `title` con el formato.
- Razón: `tel` aporta el significado y el teclado numérico; el `pattern` impone el formato y el `title` explica el error. El patrón pide que el primer dígito sea 6, 7, 8 o 9.

**Fecha de nacimiento**
- Requisito: no futura y mayor de 18 años.
- Decisión: `type="date"` + `required` + `max="2008-11-20"`.
- Razón: el navegador muestra un calendario y valida solo. Una única fecha máxima cubre las dos reglas, porque quien nació antes de esa fecha ya no es futuro y tiene 18 años o más.
- Límite: el `max` hay que actualizarlo con el tiempo.

**Contraseña**
- Requisito: mínimo 8 caracteres.
- Decisión: `type="password"` + `required` + `minlength="8"` + `autocomplete="new-password"`.
- Razón: oculta lo escrito y deja que el gestor de contraseñas proponga una.

## Envío
- `method="post"`: la contraseña no debe viajar en la dirección de la página.
- Botones **Enviar** (`submit`) y **Limpiar** (`reset`).

## Accesibilidad
- Enlace «Saltar al contenido», foco visible en todos los campos.
- Borde rojo o verde al escribir (`:user-invalid` / `:user-valid`), pero el motivo del error se da con texto (mensaje del navegador y ayuda), no solo con el color.
