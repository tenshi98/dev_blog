---
title: "Gestión Documental: corrección del tipo de usuario y de los nombres de índice"
tags:
  - Gestión Documental
  - Base de datos
---

# Gestión Documental: corrección del tipo de usuario y de los nombres de índice

## Resumen
La spec ahora usa `int(10) unsigned` para las columnas de usuario y nombra los índices únicos con `uk_`.

## Descripción

### Contexto
El installer de organizacion reveló que la spec no coincidía con la base real.

### Porqué
Una clave foránea exige el mismo tipo y signo que la columna referenciada, y las convenciones de índices del proyecto separan únicos y normales.

### Detalle
Se corrigieron 26 columnas de `specs/database.md` y el criterio de 38 hojas de índices. Se confirmaron además los valores de `mapTables`, la semilla y las FK en cascada.
