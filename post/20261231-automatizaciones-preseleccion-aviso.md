---
title: "Automatizaciones: el resumen conserva los avisos de un workflow"
tags:
  - automatizaciones
  - correccion
---

# Automatizaciones: el resumen conserva los avisos de un workflow

## Resumen

Al reabrir un workflow vuelven a verse los destinatarios del aviso y el workflow de error, y guardar ya no los borra.

## Descripción

### Contexto

Ambos campos aparecían vacíos en el resumen aunque estuvieran configurados.

### Porqué

Guardar la pantalla sin tocar nada borraba la configuración de avisos.

### Descripción

El valor preseleccionado usa ahora el mismo identificador cifrado que la opción de la lista. La protección de los identificadores no cambia. Se añadió una prueba, pendiente de ejecutar.

## Contenido del cambio

Quien edita un workflow puede guardar otros datos sin perder a quién se avisa si falla.

## Notas

Revisar los workflows que se hayan guardado desde el resumen: puede que haya que volver a elegir sus destinatarios y su workflow de error.
