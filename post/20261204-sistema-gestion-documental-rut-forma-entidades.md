---
title: Gestión documental: el RUT se guarda como en el módulo de entidades
tags:
  - Gestión documental
  - Especificación
  - SDD
  - Chile
---

# Gestión documental: el RUT se guarda como en el módulo de entidades

## Resumen

El RUT del ciudadano y del firmante externo se guardará igual que en el módulo de entidades: con puntos y guion (por ejemplo `12.345.678-5`). Todavía no se programa nada.

## Descripción

### Contexto

La especificación proponía guardar el RUT sin puntos y normalizarlo en cada módulo, y esa propuesta estaba por confirmar.

### Porqué

El usuario pidió revisar cómo trata y valida el RUT el módulo de entidades y repetirlo en este proyecto.

### Descripción

El formulario del backoffice usa el mismo campo de RUT que entidades. El portal, que no puede usar archivos del backoffice, recibe copias del plugin de formato y de la función que limita las teclas. El pasaporte sigue aparte, sin formato de RUT. Al firmar, la comparación con el certificado ignora puntos y guion solo para comparar. Queda una duda: un envío directo sin puntos pasaría la validación y podría duplicar un RUT ya guardado con puntos; se recomienda normalizarlo en el servidor y se espera la respuesta del usuario.

Entrada técnica: `docs/history/2026-12-04_sistema-gestion-documental-rut-forma-entidades--architect.md`. Amplía `docs/change_logs/20261204-sistema-gestion-documental-rut-existente-dudas-nuevas-resueltas.md`.

## Contenido del cambio

- Se retiró la forma de guardado sin puntos.
- Nueva tarea para copiar al portal el plugin y la función del RUT.
- Pruebas ajustadas y una duda abierta sobre duplicados.

## Notas

Sin cambios de código.
