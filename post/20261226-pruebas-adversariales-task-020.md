---
title: "Pruebas adversariales del asistente de correos, sexta entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del asistente de correos, sexta entrega

## Descripción

### Contexto

Las páginas que se abren desde un correo, las reglas del agente y la protección del inicio de sesión necesitaban pruebas con entradas hostiles.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-020).

### Detalle

De 1982 casos, 22 fallan, todos por defectos de gravedad baja.

## Contenido del cambio

Algunos datos con forma inesperada (una lista donde se espera un texto) cortan la petición en lugar de mostrar un mensaje claro, también en el inicio de sesión. Un mensaje de error de las reglas puede interpretar como HTML lo que la propia persona escribió.

No se ha modificado el código de la aplicación.
