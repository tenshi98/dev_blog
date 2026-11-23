---
title: "Listas y Excel sin el límite de 2500 filas"
tags:
  - listados
  - excel
  - datatables
---

# Listas y Excel sin el límite de 2500 filas

## Resumen

Los listados cargan más datos de forma asíncrona al llegar a la última página (o con "Cargar más / Cargar todo") sin perder búsqueda, orden ni paginado del plugin de tablas. El Excel puede superar 2500 filas con un tope configurable.

## Descripción

### Contexto

Toda consulta de lista se cortaba en `N_MaxItems` (2500) y el Excel truncaba a 2500.

### Porqué

Tablas con más filas no se podían listar ni exportar completas, y añadir filas a mano rompía el plugin de tablas.

### Descripción

Nuevos helpers en `ControllerBase` (`getPageParams`, `sliceMore`, `Base_GetListChunked`), carga incremental en `initDataTables()` y tope `N_MaxExportRows` en `FunctionsExportExcel`. Piloto: listado de entidades.

## Contenido del cambio

Al llegar a la última página se piden 2500 filas más. La búsqueda del plugin cubre solo lo cargado; "Filtrar" busca en toda la base. El Excel de entidades exporta hasta `MAX_EXPORT_ROWS` (20000 por defecto).

## Notas

Sin breaking changes. Opcional: definir `MAX_EXPORT_ROWS` en el entorno. Las demás listas e informes migran con la receta de `docs/architecture/ui/js-functions.md`.
