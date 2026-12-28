---
title: "Campañas de notificaciones: filtro de Crear Partida"
tags:
  - campanas
  - whatsapp
---

# Campañas de notificaciones: filtro de Crear Partida

## Resumen

`New_step2` arma las condiciones de días y repetidos con `EXISTS` y `NOT EXISTS`.

## Descripción

### Contexto

El paso 2 de Crear Partida concatenaba condiciones que podían quedar incompletas y sobrescribía la exclusión por días con la de repetidos.

### Porqué

El filtro no funcionaba y el usuario aprobó corregirlo dentro de este proyecto.

### Descripción

`New_step2` arma las condiciones de días y repetidos con `EXISTS` y `NOT EXISTS`.

## Contenido del cambio

No usar `NOT IN` con una lista armada en PHP: vacía, la consulta no es válida.

## Notas

La lista de clientes de Crear Partida respeta ahora el rango de días.
