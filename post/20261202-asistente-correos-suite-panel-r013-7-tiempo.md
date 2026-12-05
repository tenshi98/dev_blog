---
title: "Asistente de correos: pruebas del Panel contra contenido hostil lento"
tags:
  - asistente-correos
  - panel
  - pruebas
---

# Asistente de correos: pruebas del Panel contra contenido hostil lento

## Resumen

Las pruebas de la vista previa ahora detectan si el filtro vuelve a tardar demasiado con contenido muy largo y repetitivo, y fijan qué etiquetas se quitan y cuáles se conservan.

## Descripción

### Contexto

Se corrigió un caso en que un correo con cientos de miles de `<a` seguidos hacía la vista previa muy lenta.

### Porqué

Sin una prueba de tiempo, la lentitud podía volver sin que nadie lo notara.

### Descripción

Se añaden pruebas con 200 000 y 500 000 repeticiones y un tiempo máximo, más casos que confirman qué etiquetas se quitan y cuáles no.

## Contenido del cambio

- Nuevas pruebas en la carpeta de pruebas del módulo; no cambia ningún comportamiento de la aplicación.
