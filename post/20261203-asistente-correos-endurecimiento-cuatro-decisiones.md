---
title: "Asistente de correos: reintento de alertas, activación atómica, errores de BD saneados y CSP en vistas previas"
tags:
  - asistente-correos
  - seguridad
---

# Asistente de correos: cuatro endurecimientos

## Resumen

Cuatro ajustes de robustez y seguridad en el módulo asistenteCorreos.

## Descripción

### Contexto

Revisión del módulo con cuatro hallazgos que el usuario decidió corregir.

### Porqué

Evitar alertas perdidas por un fallo puntual de envío, cerrar una carrera al activar una automatización, no exponer detalles de la base de datos y reforzar el aislamiento de las vistas previas.

### Detalle

- La deduplicación de 48 h de las alertas de salud cuenta solo envíos correctos; un envío con error no impide el reintento.
- Al activar una automatización, la comprobación de casilla y destinatario activos se hace dentro de una transacción con la fila bloqueada.
- Los errores de base de datos de los jobs se guardan como mensaje genérico con código; el detalle va al log del servidor.
- Las vistas previas de plantillas llevan la misma política CSP que el Panel.

Historial técnico: docs/history/2026-12-03_asistente-correos-endurecimiento-cuatro-decisiones--developer.md
