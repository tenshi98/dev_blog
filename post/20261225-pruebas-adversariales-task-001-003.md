---
title: "Primeras pruebas adversariales: acceso y perfil"
tags:
  - testing
  - seguridad
---

# Primeras pruebas adversariales: acceso y perfil

## Resumen

El módulo de acceso y perfil ya tiene pruebas que lo atacan, y han encontrado fallos graves que siguen sin corregir.

## Descripción

### Contexto

El módulo no tenía ninguna prueba.

### Porqué

Controla quién entra al sistema.

### Descripción

Se completó la norma de pruebas, se midió el estado de las suites existentes y se crearon las del módulo `main`.

## Contenido del cambio

Entre los fallos: un usuario con sesión podría actuar como otro, elevar su tipo de usuario o borrar archivos del servidor. Detalle en `projects/pruebas-adversariales/validation/defectos.md`.

## Notas

Sin breaking changes. No cambió código de la aplicación.
