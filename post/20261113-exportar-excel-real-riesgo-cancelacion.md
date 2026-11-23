---
title: "Exportar a Excel real: ya funciona el informe de riesgo de cancelación"
tags:
  - exportacion
  - excel
  - reservas
---

# Exportar a Excel real: ya funciona el informe de riesgo de cancelación

## Resumen

El botón "Exportar a Excel" del informe de riesgo de cancelación descarga ahora un archivo .xlsx real con la última ejecución y los filtros aplicados.

## Descripción

### Contexto

Antes el botón bajaba una tabla HTML oculta con extensión .xls.

### Porqué

Entregar un archivo auténtico (fechas y porcentajes como números) con las mismas protecciones que el resto: una exportación a la vez por usuario, máximo 10 por minuto, tope de 2.500 filas con aviso y auditoría.

### Descripción

El archivo `riesgo_cancelacion.xlsx` tiene la hoja "Riesgo de cancelación" y una hoja "Filtros" con los filtros usados y los datos de la ejecución (fecha, algoritmo, muestras). Sin ejecución el libro sale vacío. Para activarlo hay que ejecutar "Actualizar Módulo" de reservas de servicios.

## Contenido del cambio

- Controlador, instalador (ruta POST nivel 1), vista y suite del informe de riesgo de cancelación.
- Detalle técnico: `docs/history/2026-11-13_exportar-excel-real-riesgo-cancelacion--developer.md`.
