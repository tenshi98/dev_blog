---
title: "Asistente Correos: revisión de la puerta S2"
tags:
  - asistente-correos
  - revision
  - seguridad
---

# Asistente Correos: revisión de la puerta S2

## Resumen

Revisión independiente de Automatizaciones, Operación, Casillas, Credenciales y BD externa. Veredicto: no aprobada por un bloqueante en el validador de SQL (`SqlGuard`) y cuatro advertencias.

## Descripción

### Contexto

Las cinco piezas de la rebanada S2 estaban implementadas y verdes en sus suites.

### Porqué

La puerta TASK-032.4 exige una revisión contra spec, arquitectura y seguridad antes de la validación final.

### Descripción

Se aplicó el checklist de 9 puntos, se ejecutaron las suites por CLI y se probó la evasión de `SqlGuard`. Los hallazgos con severidad y archivo:línea están en `projects/asistente-correos/validation/validation.md`.

## Contenido del cambio

Secretos, pertenencia al padre, permiso propio de Credenciales, interruptor de envíos reales y transacciones están correctos en lo esencial. Falla el filtro de tablas de `SqlGuard` (coma en `FROM`, nombres calificados) y quedan abiertos R-S1-7 y mejoras del interruptor (`smtp_last_ok` no se invalida al cambiar el SMTP).
