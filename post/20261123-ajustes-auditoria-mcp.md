---
title: "Escritura del MCP más acotada y auditoría más precisa"
tags:
  - mcp
  - seguridad
---

# Escritura del MCP más acotada y auditoría más precisa

## Resumen

Las tablas `core_*` y de usuarios son siempre de solo lectura, `update_record` informa si cambió algo y la auditoría distingue los errores de negocio. Se elimina la cuota de escritura propia.

## Descripción

### Contexto

La auditoría de seguridad de las tools de escritura dejó varios puntos abiertos.

### Porqué

Reducir superficie (la cuota duplicaba el límite general) y evitar resultados engañosos en la respuesta y en `tokens_mcp_log`.

### Descripción

Guarda por nombre de tabla (`READONLY_TABLES`), campo `changed` en `update_record` y `Resultado = tool-error` en el log cuando una tool devuelve un error de negocio.

## Contenido del cambio

El informe de uso anómalo contará esos `tool-error` como errores.

## Notas

Sin migración de BD. Sin verificar aún contra la BD de desarrollo.
