---
title: "Exportar a Excel de verdad: informe de reposición predictiva"
tags:
  - exportacion
  - excel
  - bodegas
---

# Exportar a Excel de verdad: informe de reposición predictiva

## Resumen

El botón "Exportar a Excel" del informe de reposición predictiva descarga ahora un .xlsx real generado en el servidor, con los filtros aplicados.

## Descripción

### Contexto

El botón bajaba una tabla HTML oculta con extensión .xls. El informe ya tenía su consulta de la última ejecución calculada.

### Porqué

Entregar un archivo auténtico (cantidades numéricas, hoja "Filtros") con límites de uso, tope de 2.500 filas con aviso y auditoría de cada descarga.

### Descripción

El servidor repite la consulta de la tabla visible (última ejecución correcta, filtros de producto y alerta), escribe 10 columnas tipadas y descarga `reposicion_predictiva.xlsx`. La tabla oculta desapareció. Para activarlo hay que ejecutar "Actualizar Módulo" de bodegas.

## Contenido del cambio

- Nuevo método de exportación, ruta POST y botón en la vista.
- Pruebas del informe actualizadas (152 comprobaciones).
