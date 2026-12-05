---
title: "Asistente de correos: el validador de SQL de la BD externa cierra nuevas evasiones"
tags:
  - asistente-correos
  - seguridad
  - fix
---

# Asistente de correos: el validador de SQL de la BD externa cierra nuevas evasiones

## Resumen

El validador de consultas de la BD externa ya no deja leer tablas no permitidas con comas tras ON/USING, STRAIGHT_JOIN ni TABLE.

## Descripción

### Contexto

La re-revisión de seguridad encontró 5 formas de esquivar la lista de tablas permitidas.

### Porqué

Impedir que una consulta propuesta por la IA lea tablas fuera del esquema descubierto.

### Descripción

Se corrigió el analizador de tablas y se añadieron pruebas de rechazo y de aceptación de consultas legítimas. Las 7 suites afectadas (2169 casos) pasan.

## Contenido del cambio

Sin cambios visibles; consultas válidas con joins, subconsultas y listas con comas siguen funcionando.

## Notas

Una columna llamada `table` sin entrecomillar se rechaza. Sin breaking changes.
