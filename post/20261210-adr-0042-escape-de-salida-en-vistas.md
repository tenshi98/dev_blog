---
title: "ADR-0042: norma de escape de salida en las vistas"
tags:
  - frontend
  - docs
  - seguridad
---

# ADR-0042: norma de escape de salida en las vistas

## Descripción

### Contexto
Tras documentar el patrón de escape y barrer 160 vistas para quitar el doble escape, la regla seguía marcada como pendiente de ADR.

### Porqué
Es una norma transversal que cita una skill, así que necesita ADR.

### Detalle
El ADR-0042 fija que cada dato se escapa exactamente una vez según su origen: los datos de Fat-Free con `double_encode=false`, los derivados por defecto, `onclick` con `addslashes`, JSON en `script` con `JSON_HEX_*` y HTML permitido saneado. `ESCAPE=false` queda solo para `asistenteCorreosPublicoBase`, y se evita `substr` sobre texto ya escapado. Por decisión del usuario, los campos de formulario de `Fnc_FormInputs` se corregirán de forma central en las plantillas (decidido, en implementación). Registro técnico: `docs/history/2026-12-10_adr-0042-escape-de-salida-en-vistas--architect.md`.
