---
title: "Pruebas adversariales del asistente de correos, primera entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del asistente de correos, primera entrega

## Resumen

Seis controladores del asistente de correos ya tienen pruebas que los atacan. Encontraron seis defectos de severidad baja, aún sin corregir.

## Descripción

### Contexto

Las suites comprobaban el funcionamiento esperado; no enviaban entradas hostiles.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-015).

### Descripción

Se atacaron entradas de formulario, identificadores, filtros, permisos, rutas sin sesión, destinos internos (SSRF) y el SQL propuesto por la IA. De 3223 casos, 7 fallan por defectos reales.

## Contenido del cambio

Los intentos de acceso sin sesión, con identificadores manipulados o hacia servidores internos se rechazaron. Quedan pendientes validaciones menores de texto, una fecha mal formada que provoca un error del servidor, un bloqueo que el filtro de SQL no detecta y un escape frágil en una tabla.

## Notas

Sin breaking changes ni acción requerida. No se ha modificado el código de la aplicación.
