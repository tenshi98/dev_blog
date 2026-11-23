---
title: "MCP: McpServer y arranque del transporte HTTP"
tags:
  - mcp
---

# MCP: McpServer y arranque del transporte HTTP

## Descripción

### Contexto
El servidor MCP de solo lectura (`admin/MCP/`) ya tenía configuración y utilidades JSON-RPC.

### Porqué
Seguir el plan de `projects/mcp-servidor`: despacho de métodos y entrada HTTP.

### Detalle
- Nueva clase `McpServer` con `handle`, `initialize` y `ping`; errores internos devuelven `-32603` sin detalle.
- Nuevo `public/index.php` con el envío de respuestas (cabeceras de seguridad, CORS de origen exacto) y la gestión de `OPTIONS` y métodos no permitidos (405).
- Quedan pendientes tools, resources, autenticación, límites y despacho, que dependen de otras épicas.
