---
title: "Observaciones solo editables por su autor y sin autoasignación de permisos"
tags:
  - seguridad
  - usuarios
---

# Observaciones solo editables por su autor y sin autoasignación de permisos

## Resumen

La gestión de usuarios limita quién modifica observaciones y permisos.

## Descripción

### Contexto

Cualquier editor podía cambiar observaciones ajenas y sus propios permisos.

### Porqué

Evitar alteración de registros y escalada de permisos.

### Descripción

El servidor valida el autor de cada observación, protege las del superadministrador y rechaza los cambios sobre los permisos propios.

## Contenido del cambio

Editar o borrar una observación escrita por otra persona muestra un error.

## Notas

Las observaciones ajenas ya no se pueden editar ni borrar.
