---
title: "Carga incremental en kanban, máquinas, productos, servicios, cotizaciones y vehículos"
tags:
  - rendimiento
  - listas
  - excel
---

# Carga incremental en kanban, máquinas, productos, servicios, cotizaciones y vehículos

## Resumen

Las listas de estos seis módulos ya no pierden filas por encima de 2500: la tabla carga el primer bloque y ofrece "Cargar más / Cargar todo". La exportación a Excel de vehículos lee por bloques y avisa si se alcanza el tope.

## Descripción

### Contexto

Cada lista cortaba en `N_MaxItems` (2500) sin avisar. El mecanismo central y el piloto de entidades (ADR-0022) ya existían.

### Porqué

Con más de 2500 registros el usuario veía datos incompletos sin saberlo, y añadir filas a mano rompe las funciones del plugin de tablas.

### Descripción

Cada lista pide un bloque de `N_MaxItems` más una fila de control, ordena de forma determinista (clave primaria al final) y devuelve las filas en un parcial `-UpdateListRows.php`; la tabla lleva `data-more-url`, `data-has-more` y `data-next-offset`. Las sub-listas de documentos, observaciones e ítems de cotización usan GET con el id cifrado en la URL. En vehículos, `exportExcel` usa `Base_GetListChunked` hasta `FunctionsExportExcel::maxRows()` y marca `truncated` si hay más. Se ajustaron las suites de pruebas de los módulos.

## Contenido del cambio

Migradas: tableros y trabajos de kanban; máquinas (listado, grupos de sensores, observaciones y documentos); productos y servicios (listado, tipos/categorías, observaciones, documentos); cotizaciones (listado, informe, ítems, productos, servicios); vehículos (listado, observaciones, documentos y Excel). Quedan sin migrar los subgrupos de sensores y las listas de tareas de kanban (agrupan filas en PHP, paginar las partiría).

## Notas

Sin breaking changes ni acción requerida. Conviene ejecutar las suites `sistemaTesteos` de los módulos en el navegador (requieren sesión web).
