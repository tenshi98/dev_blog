---
title: "Páginas indexadas del Buscador: revisar, ajustar y borrar"
tags:
  - searchindexer
  - indice
---

# Páginas indexadas del Buscador: revisar, ajustar y borrar

## Resumen

Se creó la pantalla «Páginas indexadas» del buscador, donde se ve lo que el índice tiene guardado, se busca dentro de él y se ajusta o borra cada página.

## Descripción

### Contexto

El buscador ya capturaba páginas, pero no había dónde comprobar qué quedó indexado ni cómo lo encuentra una búsqueda.

### Porqué

Sin esta revisión no se puede corregir una página mal clasificada, ocultarla o subir o bajar su posición en los resultados.

### Descripción

- Lista las páginas indexadas con su título, dirección, semilla, dominio, categoría, tipo, fecha de captura, código HTTP, si tiene poco contenido, si es pública y su estado. No se pueden crear páginas aquí: las agrega la captura.
- Al buscar un texto se ordenan por puntaje, igual que el buscador, e incluyen las páginas no públicas y las excluidas; cada búsqueda queda registrada como hecha desde administración.
- Se puede filtrar por semilla, dominio, categoría, tipo, etiqueta, fechas de captura, público, estado, poco contenido, código HTTP e idioma.
- La ficha muestra el texto extraído (siempre como texto, nunca como página), los encabezados, los datos de la página y hasta 5 páginas parecidas.
- Se pueden cambiar solo si es pública, el score (de -100 a 100), las etiquetas y el estado. Borrar una página también descuenta sus palabras del vocabulario del buscador.
