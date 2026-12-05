---
title: "Excluir el módulo cron del MCP"
tags:
  - mcp
  - cron
  - seguridad
---

# Excluir el módulo cron del MCP

## Resumen
El módulo `cron` y sus tablas `cron_*` quedan fuera del MCP: `cron` en `TokensConfig::EXCLUDED_MODULES` y `/^cron_/i` en `BLACKLIST_TABLES`.

## Descripción

### Contexto
El MCP exponía los módulos no excluidos de `TokensConfig`.

### Porqué
RF-016: la gestión de cron no debe ser accesible por tokens MCP.

### Descripción
Se añadió `'cron'` y `/^cron_/i` sin tocar el resto de valores, y un caso de prueba en `cronJobsTesting`.

## Contenido del cambio
`cron` deja de poder asignarse a un token y de aparecer en la matriz de tokens_listado; sus tablas quedan en lista negra.
