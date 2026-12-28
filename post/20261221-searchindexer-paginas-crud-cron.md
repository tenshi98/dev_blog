---
title: "Páginas semilla, captura manual y captura programada del Buscador"
tags:
  - searchindexer
  - paginas
  - cron
---

# Páginas semilla, captura manual y captura programada del Buscador

## Resumen

Se crearon la pantalla de páginas semilla del buscador, el botón «Capturar ahora» y la tarea programada que las captura sola.

## Descripción

### Contexto

El buscador ya tenía su lista de dominios permitidos, pero no había forma de indicar qué páginas leer ni de lanzar la lectura.

### Porqué

Sin páginas semilla el índice queda vacío y el buscador no encuentra nada.

### Descripción

- Se pueden crear, ver, editar y borrar páginas semilla con su profundidad, máximo de páginas, frecuencia, categoría, tipo, etiquetas e icono.
- Solo se aceptan direcciones de dominios autorizados; una dirección repetida se rechaza aunque esté escrita distinto.
- «Capturar ahora» (nivel 3) lee la página en el momento y muestra el resumen; la ficha lista las últimas capturas y lo indexado.
- Cambiar el alcance de una página reinicia su captura; cambiar categoría, etiquetas, icono o visibilidad se aplica a lo ya indexado. No se puede editar el alcance ni borrar mientras se captura.
- Cada 15 minutos la tarea programada captura hasta 20 páginas pendientes.
