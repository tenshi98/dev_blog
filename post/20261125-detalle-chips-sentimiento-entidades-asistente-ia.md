---
title: "Asistente IA: el detalle de la conversación muestra sentimiento y entidades"
tags:
  - asistenteIA
  - asistente_ia_v2
  - listado
---

# Asistente IA: el detalle de la conversación muestra sentimiento y entidades

## Resumen

Al abrir el detalle de una conversación guardada, cada turno muestra su chip de sentimiento y los chips de personas, organizaciones y lugares detectados.

## Descripción

### Contexto

Continuación de [Asistente IA: sentimiento y entidades por turno](20261125-sentimiento-ner-por-turno-asistente-ia.md). La sesión ya guardaba estos datos, pero el detalle no los leía.

### Porqué

Que lo analizado durante la sesión se pueda consultar después, sin volver a procesar nada.

### Detalle

- El detalle pide ahora las columnas de sentimiento y entidades; la vista las pinta escapadas y sin formularios.
- La exportación a TXT, SRT y VTT no cambia: no incluye sentimiento ni entidades.
- Nuevas pruebas del módulo cubren la validación de estos datos y la vista del detalle.
