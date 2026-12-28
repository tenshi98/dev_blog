---
title: "Pruebas adversariales en coreEngine"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales en coreEngine

## Resumen

La skill de testing y el agente tester ahora generan pruebas que atacan los módulos (XSS, inyección, IDs manipulados, permisos y HTTP sin sesión), sin escribir en la base de datos.

## Descripción

### Contexto

Las suites comprobaban sobre todo que el código tuviera la forma esperada.

### Porqué

Una comprobación de texto no demuestra que un ataque falle.

### Descripción

Nuevo `docs/architecture/testing/adversarial.md` con la matriz de ataques y las reglas de seguridad; `skills/testing/SKILL.md` y `agents/tester/instructions.md` la exigen. Detalle en `docs/history/2026-12-24_pruebas-adversariales-tester--documentation.md`.

## Contenido del cambio

Cada entrada de un controlador se ataca o se declara como no atacada. Las pruebas HTTP solo usan el entorno local y peticiones que la aplicación no puede guardar.

## Notas

Sin breaking changes. Las suites existentes no cambian; al ampliarlas pueden aparecer fallos reales.
