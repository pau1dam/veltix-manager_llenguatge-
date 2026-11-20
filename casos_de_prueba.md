# Casos de prueba: formulario de registro

Pruebas ejecutadas en Chromium (141) el 20 de noviembre de 2026 sobre `formulario.html`.
Datos de cada caso: email / teléfono / fecha de nacimiento / longitud de la contraseña. Cuando un campo no se cambia, lleva el valor correcto de base.

## Resultados

| Nº | Caso | Datos | Esperado | Obtenido | Mensaje del navegador |
|---|---|---|---|---|---|
| 1 | Válido: todos los campos correctos | `usuario@ejemplo.com` / `+34 666 777 888` / `2000-05-15` / 9 car. | Aceptado | Aceptado ✅ | — |
| 2 | Inválido: email vacío | `(vacío)` / `+34 666 777 888` / `2000-05-15` / 9 car. | Rechazado | Rechazado ✅ | Please fill out this field. |
| 3 | Inválido: email sin @ | `usuario.ejemplo.com` / `+34 666 777 888` / `2000-05-15` / 9 car. | Rechazado | Rechazado ✅ | Please include an '@' in the email address. 'usuario.ejemplo.com' is missing an '@'. |
| 4 | Inválido: teléfono 'abc123' | `usuario@ejemplo.com` / `abc123` / `2000-05-15` / 9 car. | Rechazado | Rechazado ✅ | Please match the requested format. |
| 5 | Inválido: teléfono sin prefijo +34 | `usuario@ejemplo.com` / `666 777 888` / `2000-05-15` / 9 car. | Rechazado | Rechazado ✅ | Please match the requested format. |
| 6 | Inválido: fecha futura (2027-01-20) | `usuario@ejemplo.com` / `+34 666 777 888` / `2027-01-20` / 9 car. | Rechazado | Rechazado ✅ | Value must be 11/20/2008 or earlier. |
| 7 | Inválido: menor de 18 (2010-06-01) | `usuario@ejemplo.com` / `+34 666 777 888` / `2010-06-01` / 9 car. | Rechazado | Rechazado ✅ | Value must be 11/20/2008 or earlier. |
| 8 | Inválido: contraseña de 7 caracteres | `usuario@ejemplo.com` / `+34 666 777 888` / `2000-05-15` / 7 car. | Rechazado | Rechazado ✅ | Please lengthen this text to 8 characters or more (you are currently using 7 characters). |
| 9 | Límite: justo 18 años hoy (2008-11-20) | `usuario@ejemplo.com` / `+34 666 777 888` / `2008-11-20` / 9 car. | Aceptado | Aceptado ✅ | — |
| 10 | Límite: contraseña de 8 caracteres exactos | `usuario@ejemplo.com` / `+34 666 777 888` / `2000-05-15` / 8 car. | Aceptado | Aceptado ✅ | — |
| 11 | Límite: email 'a@b' (sin punto en el dominio) | `a@b` / `+34 666 777 888` / `2000-05-15` / 9 car. | Aceptado | Aceptado ✅ | — |
| 12 | Inválido: fecha de nacimiento vacía | `usuario@ejemplo.com` / `+34 666 777 888` / `(vacío)` / 9 car. | Rechazado | Rechazado ✅ | Please fill out this field. |
| 13 | Límite: un día menos de 18 años (2008-11-21) | `usuario@ejemplo.com` / `+34 666 777 888` / `2008-11-21` / 9 car. | Rechazado | Rechazado ✅ | Value must be 11/20/2008 or earlier. |

Resultado global: 13 de 13 casos coinciden con lo esperado.

Los mensajes salen en inglés porque el navegador de pruebas estaba en inglés; en un navegador en español aparecen en español. Capturas de los casos 1, 2, 4, 6, 8 y 10 en `evidencias/formulario/`.

## Tabla: requisito → atributo HTML → caso de prueba

| Requisito | Atributo HTML5 | Validación cliente | Validación servidor | Casos |
|---|---|---|---|---|
| Email obligatorio | `required` | El navegador no deja enviar | Comprobar que no es nulo (NOT NULL) | 2 |
| Email con formato válido | `type="email"` | El navegador exige una `@` | Expresión regular que exija dominio con punto | 3, 11 |
| Teléfono con formato español | `type="tel"` + `pattern="\+34 [6-9][0-9]{2} [0-9]{3} [0-9]{3}"` + `title` | El navegador rechaza lo que no cuadra con el patrón | La misma expresión regular en el servidor | 4, 5 |
| Fecha obligatoria | `required` | El navegador no deja enviar | Comprobar que no es nula | 12 |
| Fecha no futura | `type="date"` + `max` | El navegador rechaza fechas posteriores al máximo | Comparar con la fecha actual | 6 |
| Mayor de 18 años | `max="2008-11-20"` (hoy menos 18 años) | El navegador rechaza fechas posteriores | Calcular la edad con la fecha de hoy | 7, 9, 13 |
| Contraseña de 8 o más caracteres | `type="password"` + `required` + `minlength="8"` | El navegador rechaza menos de 8 | Comprobar la longitud y guardarla cifrada (hash) | 8, 10 |

## Observaciones importantes

- **Caso 11:** `type="email"` acepta `a@b`, porque el navegador solo exige una `@` con texto a cada lado. Por eso el servidor debe comprobar también que el dominio lleva un punto.
- **`max` es fijo:** `2008-11-20` es la fecha de hoy menos 18 años. Cada día que pase habrá que moverlo (o calcularlo con el servidor o con JavaScript). El servidor siempre debe volver a calcular la edad. Los casos 9 y 13 comprueban el límite exacto: quien cumple 18 hoy puede registrarse y quien los cumple mañana, no.
- **La validación del navegador se puede saltar** (por ejemplo, editando el HTML en las herramientas de desarrollo). Por eso hace falta también validación en el servidor. Esta práctica no incluye servidor: la columna «Validación servidor» describe lo que habría que hacer.
- **`minlength`** solo se comprueba cuando el usuario escribe en el campo; un valor puesto por programa no lo activa.
