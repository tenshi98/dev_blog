---
title: "Los enlaces de firma externa funcionan una sola vez"
tags:
  - sistema-gestion-documental
  - firma-electronica
  - seguridad
---

# Los enlaces de firma externa funcionan una sola vez

## Resumen
Quien deba firmar sin tener cuenta recibirá un enlace personal que sirve una única vez y caduca.

## Descripción
Se creó la pieza que genera, valida y consume esos enlaces. El enlace no revela ningún dato interno, solo se guarda una huella del código, cualquier fallo muestra el mismo mensaje y diez intentos fallidos seguidos desde una misma dirección la bloquean. Incluye pruebas automáticas en verde. Detalle en `docs/history/2026-12-11_sgd-task-047-functionsfirmaenlace--developer.md`.
