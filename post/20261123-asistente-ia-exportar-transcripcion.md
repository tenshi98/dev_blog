---
title: "Asistente IA: exportar la transcripción en TXT, SRT y VTT"
tags:
  - asistente-ia
  - exportar
  - hablantes
---

# Asistente IA: exportar la transcripción en TXT, SRT y VTT

## Resumen

El detalle de una conversación permite descargar la transcripción en TXT, SRT o VTT. Los hablantes pasan a `A..F` conservando los datos antiguos.

## Descripción

### Contexto

Los turnos usaban `S1/S2` y no guardaban tiempos.

### Porqué

Poder exportar subtítulos y preparar hasta seis hablantes.

### Descripción

Nuevos formateadores y ruta `view/@id/exportar` (dueño o nivel 4, límite por usuario, auditoría sin contenido). Los turnos nuevos guardan `InicioMs/FinMs`; los antiguos se estiman. Una migración idempotente convierte `S1/S2` en `A/B` y las vistas muestran «Hablante A/B».

## Contenido del cambio

Tres enlaces de descarga en el detalle; el nombre del archivo es `conversacion-<id>.<ext>`, sin datos personales.

## Notas

Requiere ejecutar «Actualizar Modulo» para aplicar columnas, migración y ruta.
