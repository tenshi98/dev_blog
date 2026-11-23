---
title: "Exportar a Excel de verdad: los vehículos"
tags:
  - exportacion
  - excel
  - vehiculos
---

# Exportar a Excel de verdad: los vehículos

## Resumen

El botón "Exportar a Excel" de los vehículos descarga ahora un .xlsx real generado en el servidor.

## Descripción

### Contexto

El botón bajaba una tabla HTML con extensión .xls.

### Porqué

Entregar un archivo auténtico (valores tipados, hoja "Filtros") con límites de uso, tope de 2.500 filas con aviso y auditoría de cada descarga.

### Descripción

El servidor repite la consulta de la vista de exportación, escribe las columnas tipadas y descarga `Vehiculos.xlsx`. Solo con nivel 3 o superior. Para activarlo hay que ejecutar "Actualizar Módulo" de vehiculos.

## Contenido del cambio

- Nuevo método de exportación, ruta POST y botón en la vista.
- Pruebas del módulo actualizadas.
