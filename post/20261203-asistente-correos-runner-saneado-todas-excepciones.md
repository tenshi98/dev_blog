---
title: "Asistente de Correos: errores de corridas sin datos sensibles"
tags:
  - seguridad
  - asistenteCorreos
---

# Asistente de Correos: errores de corridas sin datos sensibles

## Resumen

El informe de Corridas y el resultado de los jobs ya no muestran el texto de ninguna excepción, solo un mensaje genérico y el tipo de error.

## Descripción

### Contexto

Antes solo los errores de base de datos se ocultaban; el resto mostraba el mensaje original, que podía incluir hosts, consultas o rutas.

### Porqué

Evitar fugas de información interna hacia el informe y el historial del cron.

### Detalle

Los errores de BD muestran "Error de base de datos (código X)"; cualquier otro, "Error interno (Clase)". El detalle completo se guarda solo en el log del servidor. Más información: `docs/history/2026-12-03_asistente-correos-runner-saneado-todas-excepciones--developer.md`.
