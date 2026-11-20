# Guion del vídeo (10-12 minutos)

Ten abiertos `formulario.html`, el código, `casos_de_prueba.md` y la carpeta `evidencias`. Los tiempos suman unos 11 minutos.

## 1. Introducción (1 min)
«Hola, soy [tu nombre]. En esta práctica he hecho un formulario de registro de cliente para Veltix Manager. Un formulario es como un contrato: yo defino qué datos acepto, aviso al usuario de las reglas mientras escribe y compruebo los datos cuando los envía. Voy a enseñar la estructura, los casos de prueba, qué hace el navegador y qué tendría que hacer el servidor.»

## 2. Estructura HTML (2 min)
*(Enseña el código.)*
- «Los campos van dentro de un `fieldset` con un `legend`: "Datos personales".»
- «Cada campo tiene su `label` con `for`, y debajo una ayuda enlazada con `aria-describedby`. Un lector de pantalla lee la ayuda al entrar en el campo.»
- «Pongo "(obligatorio)" en el texto para no depender solo de un asterisco.»
- «El formulario envía con `post` porque lleva una contraseña.»

## 3. Reglas de validación (2 min)
*(Enseña la tabla de `casos_de_prueba.md`.)*
- «Email: `type="email"` y `required`. Lo elegí en lugar de `text` con `pattern` porque es nativo y en el móvil abre el teclado con arroba.»
- «Teléfono: `type="tel"` con `pattern`. Pide `+34`, un primer dígito 6, 7, 8 o 9, y grupos de tres con espacios. El `title` explica el formato.»
- «Fecha: `type="date"` con `max`. Con una sola fecha máxima cubro "no futura" y "mayor de 18".»
- «Contraseña: `minlength="8"`.»

## 4. Demostración de casos (3 min)
*(Rellena el formulario en directo.)*
- **Válido (caso 1):** «Todo correcto, el navegador deja enviar.»
- **Email vacío (caso 2):** «Rechaza y marca el campo.»
- **Teléfono "abc123" (caso 4):** «Rechaza y muestra el formato esperado.»
- **Fecha futura (caso 6):** «Rechaza porque supera el máximo.»
- **Límite, contraseña de 8 caracteres (caso 10) y fecha de 18 años justos (caso 9):** «Los límites se aceptan.»
- «Con la tecla Tab recorro el formulario sin ratón y el foco siempre se ve.»

## 5. Cliente frente a servidor (2 min)
- «La validación del navegador es para ayudar al usuario: avisa rápido y sin esperar. Pero se puede saltar, por ejemplo editando el HTML desde las herramientas de desarrollo.»
- «Por eso el servidor tiene que volver a comprobar todo: que el email no sea nulo y tenga dominio con punto, que el teléfono cumpla la misma expresión regular, que la edad se calcule con la fecha de hoy y que la contraseña tenga 8 caracteres y se guarde cifrada.»
- «Un ejemplo es el caso 11: el navegador acepta `a@b`, pero el servidor debería rechazarlo. En esta práctica no hay servidor, y lo he dejado explicado en la tabla.»
- «Limitación: el `max` de la fecha es fijo y habrá que actualizarlo con el tiempo.»

## 6. Uso de IA (1,5 min)
*(Adapta esta parte a lo que hiciste de verdad.)*
- «He usado IA como ayuda para [lo que hayas hecho: revisar el patrón del teléfono, preparar los casos de prueba, etc.].»
- «Lo que he comprobado yo: [lo que hayas probado], ejecutando los casos en el navegador.»
- «Lo que he aprendido o corregido: por ejemplo, que `type="email"` es más permisivo de lo que parece.»

## 7. Validación y pruebas (1 min)
- «Pasé el HTML por el validador del W3C: [resultado; si lo has hecho tú]. Los casos están en `casos_de_prueba.md` y las capturas en `evidencias`.»

## 8. Transferencia: añadir el código postal (1,5 min)
«Si me piden añadir un código postal, copio la estructura de otro campo:»
```html
<p>
    <label for="cp">Código postal <span class="obligatorio">(obligatorio)</span></label>
    <input type="text" id="cp" name="cp" required
           inputmode="numeric" pattern="[0-9]{5}" maxlength="5"
           title="Cinco cifras, por ejemplo 46001"
           autocomplete="postal-code" aria-describedby="ayuda-cp">
    <span class="ayuda" id="ayuda-cp">Cinco cifras, por ejemplo 46001.</span>
</p>
```
«Uso `text` y no `number` porque un código postal no es una cantidad y puede empezar por cero. Añadiría los casos de prueba: vacío, con letras, de 4 cifras y de 5 cifras.»

## 9. Cierre (1 min)
«Me quedo con que el navegador ayuda al usuario, pero la seguridad es del servidor, y con que cada regla se justifica y se prueba con casos válidos y no válidos. Gracias.»
