---
title: "Reservas de servicios: listas y Excel sin límite de filas (carga incremental)"
tags:
  - reservas_servicios
  - carga-incremental
  - excel
  - ADR-0022
---

# Reservas de servicios: listas y Excel sin límite de filas (carga incremental)

## Resumen

Las listas del módulo reservas_servicios (reservas, estados, tarifas, promociones, bloqueos, cobertura, solicitudes e informes y sus sublistas) ya no pierden datos al superar las 2500 filas: cargan por bloques con "Cargar más / Cargar todo". Los Excel de los dos informes leen por bloques hasta el tope de exportación y avisan si se truncan.

## Descripción

### Contexto

Cada lista cortaba en `N_MaxItems` (2500) filas sin avisar, y el plugin de tablas del cliente perdía funciones si se añadían filas a mano.

### Porqué

Aplicar al módulo la receta de la ADR-0022 ya probada en el piloto de entidades.

### Descripción

- Controladores: `getPageParams()` + `sliceMore()`, orden determinista con la clave primaria al final y respuesta en fragmento (solo filas, con `X-Has-More`/`X-Next-Offset`).
- Vistas: las filas pasan a un parcial `-UpdateListRows.php`; la tabla declara `data-more-url`, `data-has-more` y `data-next-offset` (sublistas por GET con `data-more-method="GET"`).
- Excel (`informeReservaServicio`, `informeRiesgoCancelacion`): lectura con `Base_GetListChunked` hasta `FunctionsExportExcel::maxRows()` y `truncated` solo si hay más filas que el tope.
- Pruebas del módulo actualizadas a los nuevos contratos, con casos nuevos de carga incremental.

## Contenido del cambio

El usuario ve todas sus reservas, tarifas o gestiones aunque haya miles, sin que la pantalla se bloquee, y los informes exportados indican con claridad cuándo se han recortado.

## Notas

Sin breaking changes ni acción requerida. Agenda (calendario), widgets y catálogos de selects no se tocaron.
