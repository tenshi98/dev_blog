---
title: "Guías del Asistente Correos migradas al módulo"
tags:
  - documentacion
  - asistente-correos
---

# Guías del Asistente Correos migradas al módulo

## Resumen

Las guías del proyecto original (contrato MCP, conexión a BD, Gmail y otras) viven ahora en `admin/app/modules/asistenteCorreos/docs/`.

## Descripción

### Contexto

El origen `agente-supervisor-gotruck` es la única fuente de esas guías y está previsto retirarlo.

### Porqué

Conservar la documentación, sobre todo el contrato MCP, antes de borrar el origen.

### Descripción

Ocho guías copiadas y adaptadas en nombres de tablas y crons. `mcp.md` y `conexion-bd.md` están vigentes; las otras seis llevan un aviso porque describen pantallas y comandos del origen. Se corrigió la referencia de la regla `00_nomenclatura` y se eliminó `verify-copies.sh`.

## Contenido del cambio

Carpeta `docs/` del módulo, README del módulo y una línea de la regla base.

## Notas

Sin breaking changes. Las instalaciones ya sembradas conservan la ruta antigua en la regla de la BD.
