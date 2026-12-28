---
title: "Norma de revisión para sesión y límite de solicitudes"
tags:
  - sesion
  - arquitectura
---

# Norma de revisión para sesión y límite de solicitudes

## Resumen

Los fallos de sesión y "Demasiadas solicitudes" se repitieron. Ahora hay una norma con checklist y una prueba de regresión.

## Descripción

### Contexto

Un mismo fallo de sesión puede verse como error 404, 419 o 429.

### Porqué

Es la segunda vez que la rotación de tokens y el límite de solicitudes causan problemas.

### Descripción

Se documentó la cadena de fallo, seis reglas, el checklist de revisión y el diagnóstico en `docs/architecture/security/session-lifecycle.md`, con la decisión en el ADR-0059.

## Contenido del cambio

Quien toque la sesión debe probar peticiones paralelas, pérdida de sesión y consumo del límite.

## Notas

Sin breaking changes ni acción requerida.
