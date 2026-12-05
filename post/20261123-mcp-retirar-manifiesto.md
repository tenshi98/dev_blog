---
title: "El MCP deja de usar manifiestos por módulo"
tags:
  - mcp
  - documentacion
---

# El MCP deja de usar manifiestos por módulo

## Resumen

Se elimina el manifiesto opcional `mcp.php` (ningún módulo lo usaba) y se actualiza la documentación del MCP a la configuración vigente: niveles, escritura, catálogos `core_*` y dependencia de `tokens_listado`.

## Descripción

### Contexto

Tras separar `tokens_listado` y el MCP, el manifiesto quedó como único punto donde un módulo podía influir en el MCP, solo en un sentido.

### Porqué

Mantener una sola fuente de configuración: `TokensConfig` para módulos y `McpConfig` para tablas y columnas.

### Descripción

Se eliminó `ModuleManifest`, se simplificaron `SchemaFilter` y `ModuleScanner`, y se reescribieron README, README-TOOLS y CONEXION. ADR-0031 recoge la retirada.

## Contenido del cambio

`list_modules` muestra la carpeta del módulo como nombre.

## Notas

Borrar `admin/MCP/cache/catalogo.json` al desplegar. Sin verificar aún contra la BD de desarrollo.
