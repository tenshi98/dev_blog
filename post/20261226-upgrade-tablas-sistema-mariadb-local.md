---
title: La base de datos local vuelve a sincronizarse sin el error 558
tags: [base de datos, entorno local]
---

## Resumen

Se corrigió la causa del error 558 que impedía sincronizar la base de datos local con herramientas como Navicat.

## Descripción

### Contexto
El motor MariaDB del entorno local se había actualizado, pero sus tablas internas seguían en el formato de la versión anterior.

### Porqué
Al leer los procedimientos almacenados, el motor detectaba la diferencia y detenía la sincronización.

### Descripción
Se hizo un respaldo completo, se actualizaron las tablas internas con la herramienta oficial de MariaDB y se reinició el servicio.

## Contenido del cambio

- La consulta de procedimientos y funciones ya no da error.
- Las bases del entorno conservan todas sus tablas.

## Notas

Solo afecta al entorno local. No requiere cambios en el servidor.
