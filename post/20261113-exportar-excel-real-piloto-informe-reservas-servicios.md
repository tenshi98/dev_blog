---
title: "Exportar a Excel de verdad: ya funciona el informe de reservas de servicios"
tags:
  - exportacion
  - excel
  - reservas
---

# Exportar a Excel de verdad: ya funciona el informe de reservas de servicios

## Resumen

El botón "Exportar a Excel" del informe de reservas de servicios ahora descarga un archivo .xlsx real, generado en el servidor y con los mismos filtros que el usuario aplicó.

## Descripción

### Contexto

Hasta ahora el botón bajaba una tabla HTML con extensión .xls que Excel abría con avisos. Este informe es el primero que se migra; los demás seguirán el mismo patrón.

### Porqué

Para entregar un archivo auténtico (fechas e importes como números, hoja con los filtros usados) y proteger el sistema: sólo una exportación a la vez por usuario, un máximo de 10 por minuto, tope de 2.500 filas con aviso y registro de auditoría de cada descarga.

### Descripción

El servidor repite la misma consulta que la tabla visible, escribe el libro con columnas tipadas y una hoja "Filtros", neutraliza textos que empiecen por `=`, `+`, `-` o `@`, y lo descarga con el nombre `reservas_servicios.xlsx`. La tabla oculta que se usaba antes desapareció. Para que el botón funcione en la plataforma hay que ejecutar "Actualizar Módulo" de reservas de servicios.

## Contenido del cambio

- Nuevo método de exportación del informe, ruta POST y botón en la vista.
- Pruebas del informe actualizadas (267 comprobaciones) y del componente común (90).
- Límite de frecuencia/concurrencia y auditoría centralizados en el componente común.
