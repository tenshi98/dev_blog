---
title: "Asistente de correos: el validador de SQL rechaza números pegados a palabras"
tags:
  - asistente-correos
  - seguridad
  - fix
---

# Asistente de correos: el validador de SQL rechaza números pegados a palabras

## Resumen

Se cierra una evasión que permitía leer tablas no permitidas escribiendo `1e1from tabla`.

## Descripción

### Contexto

La base de datos lee `1e1from` como un número seguido de `FROM`, pero el validador lo veía como una sola palabra.

### Porqué

Impedir que una consulta propuesta por la IA lea tablas fuera del esquema descubierto.

### Descripción

El validador reconoce los números por separado y rechaza cualquier número pegado a letras (`1e1from`, `.1from`, `0x1from`). Los números normales (`limit 10`, `a > 1.5`, `1e3`) siguen aceptándose.

## Contenido del cambio

Sin cambios visibles salvo que consultas con números pegados a palabras se rechazan.

## Notas

Los literales `0x..`/`0b..` sin comillas también se rechazan. Sin breaking changes.
