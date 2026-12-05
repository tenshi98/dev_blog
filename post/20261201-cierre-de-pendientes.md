---
title: "Cierre de pendientes de niveles, traspasos y campañas"
tags:
  - bodegas
  - permisos
  - campanas
---

# Cierre de pendientes de niveles, traspasos y campañas

## Resumen

Se cerraron los últimos pendientes: los traspasos de bodega se borran completos, los pagos de campañas exigen la clave de operación y varias pantallas dejan de dar error 404 a usuarios de nivel básico.

## Descripción

### Contexto

Quedaban decisiones abiertas tras revisar las pruebas.

### Porqué

Evitar stock descuadrado al borrar traspasos y accesos que fallaban según el nivel del usuario.

### Descripción

- Al borrar un producto de un traspaso se borra también su contraparte y se revierte el stock de ambas bodegas.
- «Quitar filtro» y las vistas de solo lectura de entidades quedan accesibles con nivel 1; se aplicó en la base de desarrollo.
- Los pagos creados desde campañas exigen la clave de operación, igual que los de compras y ventas.

## Contenido del cambio

Detalle técnico en `docs/history/2026-12-01_cierre-pendientes-niveles-deletemov-geografia--developer.md`.
