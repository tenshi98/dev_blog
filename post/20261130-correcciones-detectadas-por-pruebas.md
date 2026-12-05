---
title: "Correcciones detectadas por las pruebas"
tags:
  - calidad
  - correcciones
---

# Correcciones detectadas por las pruebas

## Resumen

Al poner las pruebas al día salieron varios fallos reales; se corrigieron los más claros.

## Descripción

### Contexto

Las pruebas reparadas señalaron comportamientos incorrectos en varios módulos.

### Porqué

Evitar errores visibles y problemas de acceso para los usuarios.

### Descripción

- El explorador de archivos deniega o permite el acceso según el nivel correcto.
- Las reservas vuelven a avisar al solicitante cuando se marca notificar.
- Se evitaron consultas inválidas al listar usuarios y máquinas disponibles.
- Los filtros de texto parciales funcionan en todos los listados que los usan.
- «Quitar filtro» ya no falla con un 404 para usuarios de nivel básico.
- La edición de clientes de terceros quedó retirada de las pruebas.

## Contenido del cambio

Detalle técnico y pendientes en `docs/history/2026-11-30_correcciones-tras-pruebas-y-retiro-edicion-terceros--developer.md`.
