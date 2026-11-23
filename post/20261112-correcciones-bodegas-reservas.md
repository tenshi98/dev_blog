---
title: "Correcciones de los informes predictivos de reposicion y riesgo de cancelacion"
tags:
  - bodegas
  - reservas_servicios
  - informes-predictivos
---

# Correcciones de los informes predictivos de reposicion y riesgo de cancelacion

## Resumen

Se corrigen los hallazgos de review y auditoria de los informes de reposicion (bodegas) y riesgo de cancelacion (reservas): truncados con aviso, alertas falsas, hora de la BD, validacion de arrays y fuga de etiqueta en las tasas.

## Descripción

### Contexto

Los informes se implementaron con defectos detectados en `validation/review.md` y `validation/security-audit.md`.

### Porqué

Evitar datos truncados en silencio, alertas de reposicion falsas, errores 500 por parametros array y metricas sesgadas.

### Descripción

Ver `docs/history/20261112-correcciones-bodegas-reservas.md`.

## Contenido del cambio

Reposicion acota el top de productos segun las semanas, lee stock solo de los productos analizados y no alerta sin dato de stock. Riesgo calcula las tasas con leave-one-out, cuenta solo gestiones previas al cierre y muestra el total real de muestras.

## Notas

Sin breaking changes ni acción requerida (sin cambios de esquema).
