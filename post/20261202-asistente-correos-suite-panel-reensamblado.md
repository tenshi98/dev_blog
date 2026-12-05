---
title: "Asistente de correos: pruebas del Panel contra etiquetas reensambladas"
tags:
  - asistente-correos
  - panel
  - pruebas
---

# Asistente de correos: pruebas del Panel contra etiquetas reensambladas

## Resumen

Las pruebas de la vista previa del Panel ahora comprueban el resultado con un lector de HTML real, y cubren las etiquetas partidas que antes pasaban sin ser detectadas.

## Descripción

### Contexto

El filtro de la vista previa tuvo un fallo que las pruebas no vieron porque solo buscaban texto, no etiquetas reales.

### Porqué

Una prueba que mira texto no detecta una etiqueta que se vuelve a formar al borrar otra.

### Descripción

Se añaden pruebas con las variantes conocidas, contenidos anidados y una tanda aleatoria repetible; el resultado se verifica contando las etiquetas con un analizador HTML5.

## Contenido del cambio

- Nuevas pruebas de la vista previa (solo en la carpeta de pruebas del módulo); no cambia ningún comportamiento de la aplicación.
