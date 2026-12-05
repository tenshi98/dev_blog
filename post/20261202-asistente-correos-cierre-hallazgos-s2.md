---
title: "Asistente de correos: se cierran los hallazgos de seguridad pendientes de la puerta S2"
tags:
  - asistente-correos
  - seguridad
  - fix
---

# Asistente de correos: se cierran los hallazgos de seguridad pendientes de la puerta S2

## Resumen

Cambiar o borrar la credencial SMTP invalida ahora la última prueba correcta, y todas las ediciones del módulo exigen ids cifrados.

## Descripción

### Contexto

La revisión de la puerta S2 dejó tres advertencias abiertas: invalidación de `smtp_last_ok`, ids en claro y DNS rebinding.

### Porqué

Evitar activar envíos reales con una prueba SMTP de otro servidor y alinear el módulo con la convención de ids cifrados.

### Descripción

Se añadió `smtp_last_ok = NULL` en la misma transacción de Update/Delete de la credencial SMTP; Automatizaciones, Operación y Casillas descifran y validan el id; Credenciales, BD externa y Casillas rechazan enteros en claro; las vistas envían ids cifrados. Las 5 suites afectadas (1868 casos) pasan.

## Contenido del cambio

Más seguridad sin cambios visibles para el usuario del backoffice.

## Notas

R-S2-4 (DNS rebinding) queda diferido al endurecimiento posterior (TASK-026). Sin breaking changes para usuarios; clientes que enviaran ids en claro reciben 400.
