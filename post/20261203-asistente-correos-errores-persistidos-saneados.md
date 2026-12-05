---
title: "Asistente de Correos: errores guardados sin datos sensibles"
tags:
  - seguridad
  - asistenteCorreos
---

# Asistente de Correos: errores guardados sin datos sensibles

## Resumen

Los errores de casillas, correos, envíos de avisos/dudas/resúmenes y del mantenimiento programado ya no guardan el texto original de la excepción.

## Descripción

### Contexto

Esas pantallas e historiales podían mostrar hosts, consultas, rutas o credenciales contenidos en el mensaje de error.

### Porqué

Mantener el mismo criterio que en el informe de Corridas.

### Detalle

Se guarda "Error de base de datos (código X)" o "Error interno (Clase)"; el detalle completo queda solo en el log del servidor. Más información: `docs/history/2026-12-03_asistente-correos-errores-persistidos-saneados--developer.md`.
