---
title: "Recursos Humanos: el valor de la UF, con fecha verificada"
tags:
  - recursos-humanos
---

# Recursos Humanos: el valor de la UF, con fecha verificada

## Resumen

La plataforma obtiene la UF de tres fuentes y solo acepta la de la fecha pedida.

## Descripción

### Contexto

Los préstamos en UF necesitan el valor del día.

### Porqué

Una fuente atrasada puede cobrar un monto incorrecto sin que se note.

### Descripción

Se probaron las fuentes en orden, se guarda cada valor por fecha y un cron la carga cada mañana.

## Contenido del cambio

Si ninguna fuente responde, se pide el valor a mano; nunca se calcula con cero.

## Notas

El cron nace inactivo: hay que activarlo.
