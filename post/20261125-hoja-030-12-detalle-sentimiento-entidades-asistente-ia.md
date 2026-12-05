---
title: "Plan: el detalle de conversaciones recibirá Sentimiento y Entidades"
tags:
  - asistenteIA
  - asistente_ia_v2
---

# Plan: el detalle de conversaciones recibirá Sentimiento y Entidades

## Resumen

Se añade una tarea pequeña para que el detalle de una conversación cargue el sentimiento y las entidades de cada turno y así se puedan mostrar.

## Descripción

### Contexto

La pantalla de detalle ya estaba preparada para mostrar estos datos, pero la consulta de turnos no los pedía.

### Porqué

Sin esa consulta los datos no llegaban a la pantalla.

### Detalle

- Solo cambia la consulta del detalle; la exportación TXT, SRT y VTT sigue sin incluir sentimiento ni entidades.
- Es planificación: todavía no se ha tocado código.
