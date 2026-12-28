---
title: "Reservas de servicios: la agenda abre donde hay reservas"
tags:
  - reservas-servicios
  - agenda
---

# Reservas de servicios: la agenda abre donde hay reservas

## Resumen
Al filtrar la agenda con un rango amplio, el calendario abre en un periodo que contiene reservas.

## Descripción

### Contexto
Con rangos de más de una semana, el calendario mostraba solo la primera semana, que solía estar vacía.

### Porqué
El usuario no veía reservas al filtrar.

### Descripción
Un rango de más de 7 días se muestra en vista mensual, y el calendario abre en la fecha de la primera reserva del rango. Además, el detalle de una reserva al hacer clic en el calendario ya no da error 500. Verificado en navegador.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_reservas-servicios-agenda-vista-segun-rango--developer.md`.

## Notas
Sin breaking changes ni acción requerida.
