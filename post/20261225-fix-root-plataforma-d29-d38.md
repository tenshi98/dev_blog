---
title: "Correcciones en la administracion de la plataforma"
tags:
  - plataforma
  - seguridad
---

# Correcciones en la administracion de la plataforma

## Resumen

La administracion de superadministradores ya no permite convertir ni borrar cuentas comunes, y se corrigen validaciones y vistas.

## Descripción

### Contexto

Las pruebas adversariales detectaron los defectos D-29 a D-38.

### Porqué

Guardar la ficha de un usuario comun listado por error lo convertia en superadministrador.

### Descripción

Filtro y comprobacion del tipo de cuenta, borrado de archivos segun la base de datos, validaciones mas estrictas, datos de subida bien formados, filtros con caracteres especiales sin error y archivo de actualizacion para las observaciones.

## Contenido del cambio

El numero de los CRUD de prueba admite hasta 9 digitos y las redes sociales de los superadministradores deben ser direcciones http o https.

## Notas

Accion requerida: instalar la actualizacion `20261225_01_core_observaciones_edicion.sql`. Las escrituras no se ejecutaron en las pruebas.
