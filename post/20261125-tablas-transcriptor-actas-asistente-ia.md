---
title: "Tablas del Transcriptor y de Actas en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Tablas del Transcriptor y de Actas en el Asistente IA

## Resumen

El instalador del Asistente IA declara ya las tablas de transcripciones, sus segmentos y las actas, con sus índices.

## Descripción

### Contexto

Las funciones de Transcriptor y Actas necesitan guardar sus datos en la base de datos.

### Porqué

Preparar el almacenamiento antes de construir los listados y las pantallas de la fase 2.

### Detalle

- Tres tablas nuevas: transcripciones, segmentos de transcripción y actas.
- Índices por usuario y fecha, por transcripción y tiempo de inicio, y por conversación.
- Se crean al ejecutar «Actualizar Modulo»; aún no se ha probado contra una base de datos real.
