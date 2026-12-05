---
title: "Documentación contrastada con el código: lista negra, saneado y CSP"
tags:
  - documentacion
  - seguridad
---

# Documentación contrastada con el código: lista negra, saneado y CSP

## Resumen

Specs y arquitectura actualizadas con lo que el código hace de verdad tras los cambios de seguridad del 3 de diciembre.

## Descripción

### Contexto

Varias reglas estaban documentadas como pendientes de verificar.

### Porqué

La documentación debe describir el sistema real.

### Descripción

Se verificó cada afirmación leyendo el código. Se documentan la lista negra con caducidad (antes permanente) y su purga periódica, `queryNRows` con `limit`, el saneado de errores persistidos y sus excepciones deliberadas, el `csp` de los iframes de plantillas y que la deduplicación de 48 h de alertas de salud vive en la Mantención, no en Notify. Se corrigió además una mención errónea de 24 h. Queda sin verificar en un iptables real.

Detalle: `docs/history/2026-12-03_docs-contraste-lista-negra-saneado-csp--documentation.md`.
