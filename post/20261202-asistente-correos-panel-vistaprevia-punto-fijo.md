---
title: "Asistente de correos: vista previa del Panel, filtro más estricto"
tags:
  - asistente-correos
  - panel
  - seguridad
---

# Asistente de correos: vista previa del Panel, filtro más estricto

## Resumen

La vista previa ya no puede reconstruir una etiqueta de redirección a partir de fragmentos de otra.

## Descripción

### Contexto

Una etiqueta de redirección partida en trozos por otra etiqueta se volvía a formar al borrar la de en medio.

### Porqué

El filtro debía dar el mismo resultado aunque se aplicara varias veces.

### Descripción

El borrado de las etiquetas de configuración se repite hasta que no queda ninguna; si el contenido es tan retorcido que no se estabiliza, la vista previa responde «no disponible».

## Contenido del cambio

- Nada cambia para correos normales.
- Un contenido hostil se muestra sin esas etiquetas o no se muestra.
