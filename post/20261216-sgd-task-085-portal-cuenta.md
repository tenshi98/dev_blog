---
title: "Cuenta del ciudadano en el portal"
tags:
  - sistema-gestion-documental
  - portal-ciudadano
  - seguridad
---

# Cuenta del ciudadano en el portal

## Resumen
El portal ciudadano permite registrarse, verificar el correo, ingresar, salir y recuperar el acceso.

## Descripción

### Contexto
El portal público necesitaba identificar al ciudadano antes de permitirle presentar trámites.

### Porqué
Cada persona debe tener una cuenta propia y verificada, sin que desde fuera se pueda saber quién está registrado.

### Descripción
Se agregaron el registro con RUT o pasaporte, la verificación del correo con un código de 6 dígitos, el ingreso con bloqueo temporal tras varios intentos fallidos y la recuperación de la clave por correo. Las respuestas no revelan si una cuenta existe. Incluye pruebas automáticas.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-085-portal-cuenta--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
