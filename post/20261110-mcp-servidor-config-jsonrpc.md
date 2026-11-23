---
title: "Servidor MCP: configuración y utilidades JSON-RPC"
tags:
  - mcp
  - sdd
---

# Servidor MCP: configuración y utilidades JSON-RPC

## Descripción

### Contexto
El servidor MCP de coreEngine tenía solo su estructura de directorios y el arranque.

### Porqué
Hacen falta la configuración central y el manejo del protocolo antes de añadir transporte y herramientas.

### Detalle
Se añadieron `McpConfig` (protocolo, límites, cuotas, listas negras de tablas y columnas, columnas de datos personales, orígenes permitidos y límites reducibles por entorno), `McpException` y `JsonRpc` (lectura, validación y codificación de mensajes JSON-RPC 2.0). Verificado con pruebas en CLI.
