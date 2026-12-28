---
title: "Administración de cuentas de ciudadanos"
tags:
  - sistema-gestion-documental
  - ciudadanos
  - cuentas
---

# Administración de cuentas de ciudadanos

## Resumen
La institución ya puede crear, editar, buscar, inactivar y borrar cuentas de ciudadanos del portal.

## Descripción

### Contexto
El portal ciudadano necesita cuentas de personas identificadas por RUT o pasaporte.

### Porqué
La institución debe poder dar de alta a un ciudadano y evitar cuentas duplicadas aunque el RUT se escriba de otra forma.

### Descripción
Nueva pantalla de cuentas con listado, búsqueda, ficha y formularios. El RUT se valida y se guarda siempre con puntos y guion. Al crear una cuenta se envía al ciudadano un correo con un código de activación (vigente 24 horas). Una cuenta con solicitudes no se puede borrar: se inactiva. Incluye pruebas automáticas (322 casos, sin fallos).

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-078-ciudadanos-cuentas--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
