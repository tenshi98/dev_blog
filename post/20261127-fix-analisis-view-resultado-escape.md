---
title: "El detalle del análisis muestra el resultado guardado"
tags:
  - asistenteIA
  - fix
---

# El detalle del análisis muestra el resultado guardado

## Resumen
El modal "Ver" de Análisis de texto ahora muestra el resultado guardado.

## Descripción

### Contexto
El resultado se guardaba bien, pero el detalle decía que no había ninguno.

### Porqué
El framework escapa las comillas al pasar los datos a la vista y el JSON no se podía leer.

### Descripción
La vista decodifica las entidades HTML antes de leer el JSON.

## Contenido del cambio
Resumen, sentimiento o entidades se ven en el detalle.

## Notas
Sin breaking changes ni acción requerida.
