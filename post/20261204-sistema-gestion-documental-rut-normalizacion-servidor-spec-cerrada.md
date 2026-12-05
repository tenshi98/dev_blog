---
title: Gestión documental: el RUT se normaliza en el servidor y la especificación queda cerrada
tags:
  - Gestión documental
  - Especificación
  - SDD
  - Chile
---

# Gestión documental: el RUT se normaliza en el servidor y la especificación queda cerrada

## Resumen

Antes de validar y guardar, el servidor convertirá el RUT a la forma `12.345.678-5` (con `K` mayúscula). Así un RUT escrito de otra manera no se puede duplicar. La especificación queda cerrada, sin dudas abiertas; todavía no se programa nada.

## Descripción

### Contexto

Un envío directo o con Enter podía llegar sin puntos o con `k` minúscula y no se detectaba como repetido.

### Porqué

El usuario aprobó normalizar en servidor, sin crear una función compartida, y aprobó el largo de columna de 20 caracteres (el límite de 15 es solo para el RUT). Decidió además parar aquí.

### Descripción

La regla se describe una vez en la especificación técnica y la citan el alta de ciudadanos, el registro del portal y los firmantes externos, con sus pruebas. Un RUT sin guion sigue rechazado y el pasaporte no se modifica. La implementación sigue sin iniciarse.

Entrada técnica: `docs/history/2026-12-04_sistema-gestion-documental-rut-normalizacion-servidor-spec-cerrada--architect.md`. Amplía `docs/change_logs/20261204-sistema-gestion-documental-rut-forma-entidades.md`.

## Contenido del cambio

- Regla de normalización del RUT y decisiones aprobadas.
- Seguridad: la limitación de duplicados queda mitigada.
- Sección de dudas abiertas cerrada.

## Notas

Sin cambios de código.
