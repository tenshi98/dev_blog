---
title: "Carga incremental en las listas de facturación"
tags:
  - facturacion
  - carga-incremental
  - adr-0022
---

# Carga incremental en las listas de facturación

## Resumen

Las listas de documentos, el informe de documentos y las sub-listas de items, productos, servicios, pagos y guías cargan ahora por bloques en lugar de cortarse a 2500 filas.

## Descripción

### Contexto

Cada lista del módulo facturacion estaba acotada por `N_MaxItems` y perdía filas por encima del tope.

### Porqué

Aplicar el ADR-0022 (carga incremental) ya probado en el piloto de entidades.

### Descripción

Los controladores piden bloques de `N_MaxItems` filas (más una para detectar si hay más) con orden determinista y responden fragmentos de filas con `X-Has-More` / `X-Next-Offset`. Las vistas separan las filas en `*-UpdateListRows.php` y declaran `data-more-url`, `data-has-more` y `data-next-offset`. Las sub-listas (solo GET) usan `data-more-method="GET"`. Las suites del módulo se ajustaron a los nuevos conteos.

## Contenido del cambio

El usuario ve el botón "Cargar más / Cargar todo" en las tablas con más filas que el bloque, sin perder datos.

## Notas

Sin breaking changes ni acción requerida. El módulo no tiene exportación Excel.
