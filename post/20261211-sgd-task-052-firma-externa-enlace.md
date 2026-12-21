---
title: "Las personas externas ya pueden firmar o rechazar un documento desde un enlace"
tags:
  - sistema-gestion-documental
  - firma-electronica
  - seguridad
---

# Las personas externas ya pueden firmar o rechazar un documento desde un enlace

## Resumen
Quien no tiene cuenta puede abrir su enlace personal, revisar el documento y firmarlo con su certificado o rechazarlo indicando el motivo.

## Descripción
Se creó una página pública independiente del sistema interno. El enlace sirve una sola vez y caduca; si es inválido, vencido o ya usado se muestra siempre el mismo mensaje. La clave y el certificado solo se usan en el momento de firmar y no se guardan; tras cinco intentos fallidos el enlace se bloquea un tiempo. Un proceso por hora limpia los enlaces vencidos. Incluye pruebas automáticas en verde y una comprobación real de las cuatro rutas. Detalle en `docs/history/2026-12-11_sgd-task-052-firma-externa-enlace--developer.md`.
