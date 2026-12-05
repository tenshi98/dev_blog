---
title: "El MCP publica catálogos y escribe según el nivel del token"
tags:
  - mcp
  - tokens
  - seguridad
---

# El MCP publica catálogos y escribe según el nivel del token

## Resumen

El MCP expone ahora los catálogos `core_*` como módulo `core` de solo lectura y ofrece `update_record`, `create_record` y `delete_record` según el nivel (2, 3, 4) que el token tiene en cada módulo.

## Descripción

### Contexto

Los niveles ya se asignaban desde la pestaña Permisos del token, pero el MCP solo leía.

### Porqué

Que el nivel concedido tenga efecto real y que los catálogos (estados, tipos, ubicación) estén disponibles sin asignarlos módulo a módulo.

### Descripción

Escritura de un registro por llamada, solo en columnas visibles y con validación por tipo, con cuota propia y auditoría de nombres de columna (no de valores). Nunca sobre catálogos, usuarios ni tablas de tokens. Decisión en ADR-0031.

## Contenido del cambio

Los tokens con nivel 1 siguen siendo de solo lectura y no ven las tools de escritura.

## Notas

Acción del operador: GRANT de lectura sobre las `core_*` y de escritura por tabla para la cuenta MySQL del MCP. Sin ellos las tools responden error interno. Sin verificar aún contra BD de desarrollo.
