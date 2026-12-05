---
title: "Asistente de correos: decisiones sobre la pestaña Equivalencias"
tags:
  - asistente-correos
  - especificacion
---

# Asistente de correos: decisiones sobre la pestaña Equivalencias

## Resumen

Se fijan en la especificación las reglas de edición, filtrado y semilla de Equivalencias tras la revisión, y se crean las tareas para aplicarlas.

## Descripción

### Contexto

La revisión dejó cuatro puntos abiertos sobre la pestaña Equivalencias.

### Porqué

Una equivalencia corregida por una persona debía figurar como «usuario» y recuperar su salud al revisarla, como en el sistema de origen.

### Descripción

Se reescribió el contrato de la pestaña, se fijaron las reglas (origen y salud al editar, solo equivalencias de lugar, reimportar la semilla como en el origen) y se añadieron tres tareas: dos de desarrollo y una de pruebas.

## Contenido del cambio

Al editar el lugar o su id, la equivalencia pasa a origen «usuario»; al quitar la revisión, su salud vuelve a 100. La lista y el detalle solo muestran equivalencias de tipo lugar.

## Notas

Sin breaking changes ni acción requerida: solo documentación; el código se ajusta en las tareas 012.20 a 012.22.
