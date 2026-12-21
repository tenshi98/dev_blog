---
title: "Cada usuario puede guardar su certificado de firma de forma segura"
tags:
  - sistema-gestion-documental
  - firma-electronica
  - seguridad
---

# Cada usuario puede guardar su certificado de firma de forma segura

## Resumen
Ya existe la pieza que recibe el certificado de firma de un usuario, lo valida y lo guarda cifrado.

## Descripción
Se comprueba que la clave sea correcta, que el certificado esté vigente y que no esté repetido. La clave nunca se guarda: se usa solo en el momento. El usuario puede dar de baja sus certificados. Incluye pruebas automáticas en verde. Detalle en `docs/history/2026-12-11_sgd-task-046-functionsfirmacertificados--developer.md`.
