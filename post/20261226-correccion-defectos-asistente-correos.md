---
title: Asistente de correos más estricto con lo que recibe
tags: [seguridad, validacion, asistente-correos]
---

## Descripción

Segunda tanda de correcciones de las pruebas adversariales, centrada en el asistente de correos.

- Al cambiar el servidor o el usuario de una casilla o credencial hay que escribir de nuevo la contraseña: antes se conservaba y «Probar» podía enviarla al servidor nuevo.
- Las consultas generadas para la base externa ya no pueden leer tablas fuera del esquema usando nombres de consultas intermedias.
- Una duda de fecha respondida con una fecha que no existe sigue abierta.
- Respuestas inesperadas de la IA, del sistema externo o de un formulario ya no cortan la petición.
- Los usuarios sin un nivel de permiso válido no ven botones de escritura.

No hay cambios de base de datos.
