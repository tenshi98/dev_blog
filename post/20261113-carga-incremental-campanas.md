---
title: "Campañas: listas y Excel sin el tope de 2500 filas"
tags:
  - campanas
  - listados
  - excel
---

# Campañas: listas y Excel sin el tope de 2500 filas

## Resumen

Las listas de campañas, pagos, exportación, ventas por cliente y segmentación cargan más filas al llegar a la última página, y los Excel del módulo exportan hasta el tope configurable (`MAX_EXPORT_ROWS`, 20000 por defecto).

## Descripción

### Contexto

Las listas y exportaciones de `campanas` se cortaban en 2500 filas.

### Porqué

Aplicar la carga incremental (ADR-0022) ya disponible en el piloto de entidades.

### Descripción

Se migraron 5 listas (gestionCampanas, pagosCampanas, exportarCampanas, informeVentas, informeSegmentacionClientes) con parcial de filas y atributos `data-more-*`, y 8 exportaciones Excel (informeVentas, segmentación, exportar, detalle, costos, pérdidas, partidas y partidas finalizadas) con lectura por bloques. Las listas con totales, agrupaciones en PHP o agregados se dejaron sin migrar. Detalle en `docs/history/20261113-carga-incremental-campanas.md`.

## Contenido del cambio

El usuario ve el resto de filas con "Cargar más / Cargar todo" sin perder búsqueda ni paginado. La búsqueda del plugin cubre solo lo cargado; "Filtrar" consulta toda la base. Los Excel avisan si superan el tope.

## Notas

Requiere que `ControllerBase::Base_GetListChunked()` exista (hoy falta en el archivo compartido): sin él los Excel migrados fallan. Sin otros breaking changes.
