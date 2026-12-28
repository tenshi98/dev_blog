---
title: "Sinónimos del Buscador: crear y mantener grupos de palabras equivalentes"
tags:
  - searchindexer
  - sinonimos
---

# Sinónimos del Buscador: crear y mantener grupos de palabras equivalentes

## Resumen

Se creó la pantalla «Sinónimos» del buscador, donde se definen grupos de palabras que el buscador trata como equivalentes.

## Descripción

### Contexto

El buscador ya sabía ampliar una búsqueda con sinónimos, pero no había dónde cargarlos ni mantenerlos.

### Porqué

Sin esta pantalla, quien busque «truck» no encuentra las páginas que dicen «camión», salvo que alguien edite la base de datos.

### Descripción

- Cada grupo tiene un nombre, un estado y una lista de palabras o frases, escritas una por línea o separadas por coma. No importan las mayúsculas ni las tildes: `Camión`, `camion` y `CAMIÓN` son la misma palabra y se guarda una sola vez.
- Un grupo necesita entre 2 y 50 palabras distintas, de hasta 100 caracteres cada una. El nombre del grupo no se puede repetir.
- Una palabra no puede estar en dos grupos: si ya está en otro, el sistema avisa cuál («Términos ya usados en otro grupo: …»). Al editar un grupo, sus propias palabras no cuentan como repetidas.
- Al editar, la lista de palabras se reemplaza completa; al borrar, se elimina el grupo con todas sus palabras. Si algo falla a mitad, no queda nada guardado a medias.
- El listado muestra el nombre, las palabras (hasta 255 caracteres) y el estado, y se puede filtrar por nombre, por palabra y por estado.
- Un grupo inactivo deja de ampliar las búsquedas.
