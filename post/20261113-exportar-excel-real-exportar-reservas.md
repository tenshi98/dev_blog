---
title: "Exportar a Excel real: ya funciona la exportación de reservas de espacios"
tags:
  - exportacion
  - excel
  - reservas
---

# Exportar a Excel real: ya funciona la exportación de reservas de espacios

## Resumen

El botón "Exportar a Excel" de Exportar Datos (reservas de espacios) descarga ahora un archivo .xlsx real con los filtros aplicados.

## Descripción

### Contexto

Antes el botón bajaba una tabla HTML oculta con extensión .xls.

### Porqué

Entregar un archivo auténtico (fechas y costos como números) con las mismas protecciones que el resto: una exportación a la vez por usuario, máximo 10 por minuto, tope de 2.500 filas con aviso y auditoría.

### Descripción

El archivo `reservas.xlsx` tiene la hoja "Reservas de espacios" (14 columnas, con hora de inicio y de término separadas) y una hoja "Filtros" con los filtros usados. Para activarlo hay que ejecutar "Actualizar Módulo" de reservas de espacios.

## Contenido del cambio

- Controlador, instalador (ruta POST nivel 1 en lugar de la GET anterior), vista y suite de exportarReservas.
- Detalle técnico: `docs/history/2026-11-13_exportar-excel-real-exportar-reservas--developer.md`.
