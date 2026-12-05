---
title: "Asistente de correos: pruebas de la edición de equivalencias contra el controlador real"
tags:
  - asistente-correos
  - equivalencias
  - testing
---

# Asistente de correos: pruebas de la edición de equivalencias contra el controlador real

## Resumen

La suite de Equivalencias ahora comprueba, ejecutando el controlador de verdad, el origen y la salud al editar, el filtro de equivalencias de lugar y la reimportación de la semilla.

## Descripción

### Contexto

Tras cambiar la edición (origen y salud) y limitar lista, detalle y edición a las equivalencias de lugar, cuatro pruebas fijaban el comportamiento anterior y las nuevas reglas no tenían cobertura.

### Porqué

Estas reglas son de comportamiento y dependen de una transacción con la fila bloqueada; solo se pueden garantizar ejecutando la edición real y mirando la base de datos.

### Descripción

La suite pasa de 712 a 785 casos. Las pruebas lanzan el controlador en un proceso aparte con datos de prueba que se borran al terminar. Cubren cuándo una equivalencia pasa a ser del usuario, cuándo recupera salud 100, que los campos del servidor se ignoran, que un fallo a mitad de la edición lo revierte todo, el 404 para filas de otro tipo y el comportamiento aceptado de la semilla (una equivalencia desactivada se recrea activa al reimportar). 40 mutaciones del controlador fueron detectadas.

## Contenido del cambio

Solo archivos de pruebas y registro; el producto no cambia.
