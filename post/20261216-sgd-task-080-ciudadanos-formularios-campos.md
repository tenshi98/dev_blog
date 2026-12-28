---
title: "Campos de los formularios de trámite"
tags:
  - sistema-gestion-documental
  - ciudadanos
  - formularios
---

# Campos de los formularios de trámite

## Resumen
La institución ya puede definir los campos que el ciudadano llena en cada formulario de trámite.

## Descripción

### Contexto
Cada formulario del portal ciudadano pide datos además de los archivos.

### Porqué
Cada trámite necesita sus propios datos (motivo, RUT, fecha, opción de una lista).

### Descripción
Desde la ficha del formulario, pestaña «Campos», se pueden agregar, ver, editar y borrar campos. Cada campo tiene etiqueta, clave única dentro del formulario, tipo (texto, número, fecha, lista o área de texto), si es obligatorio, orden y, en las listas, sus opciones. Incluye pruebas automáticas (258 casos, sin fallos).

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-080-ciudadanos-formularios-campos--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
