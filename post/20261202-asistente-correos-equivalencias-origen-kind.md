---
title: "Asistente de correos: editar una equivalencia ahora marca su origen y solo se ven las de lugar"
tags:
  - asistente-correos
  - equivalencias
---

# Asistente de correos: editar una equivalencia ahora marca su origen y solo se ven las de lugar

## Resumen

Al editar una equivalencia, si se cambia el lugar o su identificador pasa a figurar como creada por el usuario, y al quitarle la marca de revisión recupera la salud completa. Además, la pestaña solo muestra equivalencias de lugar.

## Descripción

### Contexto

La edición no distinguía entre una equivalencia aprendida por el agente y una corregida a mano, y la lista podía incluir filas de otro tipo.

### Porqué

Así se conserva el criterio del sistema original: lo que una persona corrige deja de considerarse automático, y una equivalencia revisada vuelve a ser fiable.

### Descripción

Cambiar el lugar o su identificador marca la equivalencia como del usuario; cambiar solo la revisión o el estado activo no lo hace. Pasar de «en revisión» a «revisada» fija su salud en 100. Las filas de otro tipo no aparecen en la lista, el detalle ni la edición, y responden como inexistentes.

## Contenido del cambio

Cambio de servidor en la edición y las consultas de equivalencias; sin cambios de pantallas.

## Notas

Las pruebas automáticas de esta pestaña se actualizan en la siguiente tarea.
