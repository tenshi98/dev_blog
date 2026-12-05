---
title: "Asistente de correos: ruta del almacenamiento en los documentos del proyecto"
tags:
  - asistente-correos
  - documentacion
---

# Asistente de correos: ruta del almacenamiento en los documentos del proyecto

## Resumen

Los documentos vivos del proyecto asistente-correos (requisitos, arquitectura, validación, README e implementación) citan ahora la ruta nueva del almacenamiento privado del módulo.

## Descripción

### Contexto

El almacenamiento pasó a `admin/app/modules/asistenteCorreos/storage/`.

### Porqué

Evitar que los documentos del proyecto contradigan la enmienda de ADR-0033.

### Detalle

Se cambió solo la ruta en RT-011, `architecture.md`, V-16, D-17 y la nota operativa de `implementation.md`. Las tasks y las filas históricas se conservan.
