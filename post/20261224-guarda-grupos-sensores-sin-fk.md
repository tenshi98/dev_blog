---
title: Aviso claro al borrar un grupo de sensores en uso
tags:
  - Máquinas
---

# Aviso claro al borrar un grupo de sensores en uso

## Resumen

Al intentar borrar un grupo de sensores que tiene subgrupos, se muestra un aviso en lugar de un error.

## Descripción

### Contexto

Una clave foránea antigua impedía el borrado y el usuario veía un error genérico.

### Porqué

Para dar un mensaje comprensible y dejar la base sin claves foráneas.

### Descripción

La aplicación comprueba ahora los subgrupos antes de borrar y que el grupo exista al crear o editar un subgrupo.

## Contenido del cambio

- Borrar un grupo con subgrupos muestra el motivo.

## Notas

Sin acciones requeridas.
