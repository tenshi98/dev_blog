---
title: Pruebas de borrado que ahora sí envían datos, y crons sin ejecución real
tags: [pruebas, seguridad]
---

## Descripción

Las pruebas por consola no hacían llegar el contenido de las peticiones de borrado, así que varias pantallas quedaban sin probar. Ya se envía y se comprueba que llega.

- En asistente de correos y portal ciudadano se prueba el borrado con identificadores manipulados y con datos propios de prueba.
- Las pruebas de los respaldos documentales ya no generan respaldos reales.
- Se borraron los archivos temporales que las pruebas habían dejado en el servidor.

Apareció un defecto menor: borrar un campo de formulario que no existe responde como si se hubiera borrado. Queda registrado sin corregir.
