---
title: "Reservas de espacios y Bodegas cargan sus listas por bloques y exportan sin el tope de 2500 filas"
tags:
  - "carga-incremental"
  - "reservas_espacios"
  - "bodegas"
  - "excel"
---

# Reservas de espacios y Bodegas cargan sus listas por bloques y exportan sin el tope de 2500 filas

## Resumen

Las tablas de reservas, espacios, solicitantes, catálogos, movimientos, stock y reposición ya no se cortan en 2500 filas: se cargan por bloques ("Cargar más / Cargar todo") y los dos Excel leen hasta el tope de exportación configurado.

## Descripción

### Contexto

Estos módulos limitaban cada lista a `N_MaxItems` (2500) y el aviso de Excel truncado saltaba con ese mismo número. El mecanismo común de carga incremental (ADR-0022) y el piloto de entidades ya estaban hechos.

### Porqué

Con más de 2500 registros se perdían datos en pantalla y en la exportación, y añadir filas a mano rompía el plugin de tablas.

### Descripción

- 18 listas migradas (13 con `/search`, incluidos 2 informes, y 5 sub-listas por id) con el mismo patrón del piloto: primer bloque, orden determinista con la clave primaria al final y filas servidas como fragmento (`*-UpdateListRows.php`).
- `exportarReservas` e `informeReposicion` exportan con `Base_GetListChunked` hasta `N_MaxExportRows` y avisan de truncado solo al superarlo.
- Pruebas de los dos módulos actualizadas a los nuevos conteos y aserciones (no ejecutables fuera de la sesión web).
- Quedan sin migrar `informeReservas` (sus totales dependen de todas las filas), pasillos y racks (tablas sin plugin), distribución 3D y widgets.

## Contenido del cambio

Quien trabaje con muchas reservas, solicitantes, movimientos o productos ve la primera tanda de filas al instante y puede pedir más o todas; el Excel ya no se corta en 2500.

## Notas

Sin breaking changes ni acción requerida. Pendiente validar las suites desde `sistemaTesteos` y probar en navegador con volúmenes grandes. Detalle técnico: `docs/history/20261113-carga-incremental-espacios-bodegas.md`.
