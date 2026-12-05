---
title: "El helper de exportación pasa a llamarse FunctionsExportData"
tags:
  - Exportación
  - Excel
  - Refactor
---

# El helper de exportación pasa a llamarse FunctionsExportData

## Resumen

El helper que genera los Excel del sistema se renombra a `FunctionsExportData` y sus métodos pasan a `buildExcel` y `downloadExcel`, para poder sumar PDF con las mismas garantías. Las exportaciones existentes siguen funcionando igual.

## Descripción

### Contexto

El helper de exportación se llamaba `FunctionsExportExcel` y sus métodos `build` y `download`. Lo usaban 20 informes y listados de 8 módulos.

### Porqué

El sistema de gestión documental exigirá reportes descargables en PDF y en Excel con la misma cuota por usuario, el mismo tope de filas y la misma auditoría. Un nombre pensado solo para Excel inducía a error (ADR-0035).

### Descripción

Se renombró la clase y su archivo, los métodos y los privados de Excel; se actualizaron los 20 controladores, las 21 suites de pruebas, los comentarios de configuración y toda la documentación (ADR-0021 y ADR-0022 con su nota de enmienda). Se validó con las suites de los 8 módulos, idénticas a las de antes del cambio, y con una exportación `.xlsx` real por módulo.

## Contenido del cambio

Para quien usa el sistema no cambia nada: los botones de exportar a Excel dan los mismos archivos. Para quien programa, la clase es `FunctionsExportData` y la descarga se pide con `downloadExcel()`. El soporte de PDF llegará en una fase posterior.

## Notas

Sin breaking changes para los usuarios. Si existe código externo que use `FunctionsExportExcel`, debe actualizarse (no hay alias de compatibilidad).
