---
title: "Exportar a Excel de verdad: las entidades"
tags:
  - exportacion
  - excel
  - entidades
---

# Exportar a Excel de verdad: las entidades

## Resumen

El botón "Exportar a Excel" de las entidades descarga ahora un .xlsx real generado en el servidor.

## Descripción

### Contexto

El botón bajaba una tabla HTML con extensión .xls.

### Porqué

Entregar un archivo auténtico (valores tipados, hoja "Filtros") con límites de uso, tope de 2.500 filas con aviso y auditoría de cada descarga.

### Descripción

El servidor repite la consulta de la vista de exportación, escribe las columnas tipadas y descarga `Entidades.xlsx`. Solo con nivel 3 o superior. Para activarlo hay que ejecutar "Actualizar Módulo" de entidades.

## Contenido del cambio

- Nuevo método de exportación, ruta POST y botón en la vista.
- Pruebas del módulo actualizadas.
