---
title: Cierre de los defectos pendientes de las pruebas adversariales
tags: [seguridad, pruebas, correccion]
---

## Descripción

Las pruebas adversariales habían dejado algunos casos a la espera de decisión. Ya están corregidos, sin cambios de tabla.

- Las contraseñas guardadas de correo y base de datos externa se piden de nuevo si cambia el puerto o el cifrado, además del servidor y el usuario.
- El formato de numeración de un tipo documental debe incluir `{TIPO}`, para que dos tipos no generen el mismo número.
- No se puede borrar ni renombrar un campo de formulario que la plantilla del trámite usa.
- El portal ciudadano rechaza saltos de línea en los campos de una línea.
- En tokens y clientes OAuth se rechazan puertos con texto en las direcciones de retorno y el valor `0` como identificador.

Validado por consola con las suites de los módulos tocados; no se probó en navegador.
