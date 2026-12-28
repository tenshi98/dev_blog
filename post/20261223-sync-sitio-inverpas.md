---
title: El sitio de Inverpas al día en seguridad y con el contacto reparado
tags: [sitios, seguridad, inverpas]
---

## Descripción

El sitio de Inverpas no había recibido la sincronización técnica que ya tenían otros sitios públicos, y su formulario de contacto no funcionaba. Se actualizó tomando csjpro como referencia, sin cambiar el diseño ni los textos.

## Qué cambia

- El formulario de contacto envía los campos correctos a ventas@inverpas.com y avisa cuando el envío falla.
- Las credenciales salen del código y pasan a un archivo `.env`.
- Se añaden protección CSRF, límite de solicitudes, registro privado de errores y bloqueo web de los logs.
- Se corrigen la página de error y dos enlaces rotos.

La entrega real del correo queda por probar.
