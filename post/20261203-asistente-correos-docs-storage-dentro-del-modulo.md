---
title: "Asistente de Correos: documentación del almacenamiento dentro del módulo"
tags:
  - asistenteCorreos
  - documentacion
---

# Asistente de Correos: documentación del almacenamiento dentro del módulo

## Resumen

La documentación de arquitectura, especificaciones y la decisión ADR-0033 ahora indican la ubicación real de los archivos privados del Asistente de Correos.

## Descripción

### Contexto

Los archivos privados pasaron a la carpeta del propio módulo, pero los documentos seguían citando la ubicación anterior.

### Porqué

Que los documentos coincidan con el código y avisen de la operativa nueva.

### Descripción

Se actualizó la ruta a `admin/app/modules/asistenteCorreos/storage/` y se añadió una enmienda fechada a la decisión. Se documentó que al desplegar o reinstalar hay que excluir `storage/`, que el usuario del servidor web debe poder escribir en la carpeta del módulo, que la protección depende de `.htaccess` y que los respaldos deben incluir `storage/`. Más información: `docs/history/2026-12-03_asistente-correos-docs-storage-dentro-del-modulo--documentation.md`.

## Contenido del cambio

Solo documentación; no cambia el comportamiento del sistema.
