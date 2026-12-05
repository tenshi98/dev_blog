---
title: El motor del Asistente Correos ya vive dentro del módulo
tags:
  - Asistente Correos
  - Motor
  - Seguridad
---

# El motor del Asistente Correos ya vive dentro del módulo

## Resumen

El motor que lee los correos, entiende las solicitudes y envía las dudas ya está integrado en el módulo Asistente Correos, adaptado a las tablas, claves y rutas de la plataforma, con protección contra conexiones a redes internas.

## Descripción

### Contexto

El asistente se basa en un motor ya probado en otro sistema. Faltaba traerlo al módulo y hacer que use las tablas, el cifrado y las carpetas privadas de la plataforma.

### Porqué

Reutilizar un motor probado reduce el riesgo, pero sus nombres de tablas, su forma de guardar claves y de firmar enlaces eran los del sistema de origen.

### Descripción

- Se copiaron las 15 carpetas del motor y las plantillas de correo, cambiando solo los nombres de tabla y de la columna de cliente (ahora automatización).
- Las credenciales se cifran con una clave derivada de la clave de la plataforma; los enlaces de las dudas llevan firma y vencimiento.
- Los correos de prueba, los registros y las vistas previas van a una carpeta privada del servidor.
- Antes de conectar a un servidor SMTP, IMAP, MCP o a la base externa de un cliente, se comprueba que sea público (no localhost ni red interna).
- Cada automatización activa se procesa por separado y deja su registro de corrida; un fallo en una no detiene a las demás.
- Se verificó con una corrida de extremo a extremo con datos simulados: correos leídos, cargas creadas, dudas generadas y envíos simulados.

## Contenido del cambio

El administrador podrá activar automatizaciones sobre un motor que ya funciona de punta a punta en modo de prueba, sin enviar correos reales.

## Notas

Si se cambia la clave de la plataforma `ENCODE_KEY_3`, hay que volver a introducir las credenciales guardadas. Quedan pendientes los topes globales de gasto de IA, que esperan a otra tarea.
