---
title: "Error de token de seguridad al guardar"
tags:
  - sesion
  - correccion
---

# Error de token de seguridad al guardar

## Resumen

En el hosting, guardar formularios podía responder "Token de seguridad inválido o expirado". Se cambió la cookie de sesión y se añadió un diagnóstico.

## Descripción

### Contexto

El fallo aparecía en el subdominio del hosting, incluso tras el reintento automático.

### Porqué

El servidor no conservaba la sesión donde se guarda el token. La causa probable es la cookie de sesión.

### Descripción

La cookie de sesión tiene ahora un nombre propio y se limita al host exacto. Cuando la sesión se reconstruye, el log indica si la cookie llegó. Detalle en `docs/history/2026-12-26_csrf-cookie-sesion-php--debugger.md`.

## Contenido del cambio

Evita choques con las sesiones de otras aplicaciones del mismo dominio.

## Notas

Hay que subir los archivos al hosting y recargar la página. Corrección no confirmada todavía en ese entorno.
