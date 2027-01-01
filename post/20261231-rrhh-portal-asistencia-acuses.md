---
title: "Portal de trabajadores: asistencia, permisos y acuses"
tags:
  - recursos-humanos
  - portal
---

# Portal de trabajadores: asistencia, permisos y acuses

## Resumen

El trabajador puede marcar, revisar su asistencia, oponerse a una corrección, pedir permisos y dar acuse de recibo desde el portal.

## Descripción

### Contexto

El portal solo ofrecía datos personales, préstamos, bonificaciones y solicitudes.

### Porqué

Las correcciones de marcas necesitan que el trabajador pueda oponerse antes de aplicarse.

### Descripción

Se agregaron las pantallas, el helper de acuses y los permisos MySQL necesarios, y el egreso ahora cierra las sesiones abiertas. Las pruebas están escritas y **sin ejecutar**.

## Contenido del cambio

El trabajador tiene comprobante verificable de cada marca y plazo para discutir los cambios que proponga RR.HH.

## Notas

Acción requerida: aplicar `20261231_04_recursosHumanos_plazo_oposicion.sql` antes de activar el cron y volver a aplicar `portal_trabajadores_usuario.sql`.
