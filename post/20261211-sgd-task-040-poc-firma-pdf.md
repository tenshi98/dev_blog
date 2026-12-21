---
title: "La firma electrónica de PDF queda validada: GO para construirla"
tags:
  - sistema-gestion-documental
  - firma-electronica
  - pdf
---

# La firma electrónica de PDF queda validada: GO para construirla

## Resumen
La prueba de concepto de firma PDF con certificados `.p12` funcionó, incluida la verificación en Adobe Acrobat Reader, y se habilita la construcción de los flujos de firma.

## Descripción
Se generó una cadena de certificados de prueba y se firmó un PDF una y dos veces con una actualización incremental propia; la primera firma sigue válida tras la segunda y una alteración posterior se detecta. Lo validaron `pdfsig`, `openssl` y, el 2026-12-11, Adobe Acrobat Reader (verificación del usuario). La decisión GO y los límites hallados quedan en el ADR-0036. Detalle en `docs/history/2026-12-11_sgd-task-040-poc-firma-pdf--developer.md`.
