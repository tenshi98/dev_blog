---
title: "MCP: estructura protegida y bootstrap"
tags:
  - mcp
  - seguridad
---

# MCP: estructura protegida y bootstrap

## Resumen

Se crea `admin/MCP/` con `.htaccess` por carpeta (solo `public/` accesible) y `bootstrap.php` de arranque sin sesión.

## Descripción

### Contexto

El servidor MCP del proyecto `mcp-servidor` aún no tenía código.

### Porqué

Proteger desde el inicio el código interno (H-12) y garantizar que los errores no filtren rutas (H-2, H-9).

### Descripción

Siete `.htaccess` (raíz, public, src, config, bin, cache, docs) y `bootstrap.php`. Verificado con curl contra Apache: 403 en archivos internos, 413 sobre 1 MiB, cabecera `Authorization` propagada; un aviso PHP forzado responde `-32603 Internal error`.

## Contenido del cambio

Base lista para las clases del servidor MCP.

## Notas

Sin breaking changes ni acción requerida.
