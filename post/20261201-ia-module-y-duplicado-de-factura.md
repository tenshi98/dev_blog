---
title: "Módulo de IA más seguro y factura duplicada depurada"
tags:
  - ia
  - facturacion
  - seguridad
---

# Módulo de IA más seguro y factura duplicada depurada

## Resumen

El módulo de consultas con IA valida mejor sus entradas y escapa lo que muestra; además se depuró un documento de compra duplicado y ya no se pueden registrar dos documentos iguales del mismo proveedor.

## Descripción

### Contexto

Las pruebas nuevas del módulo de IA mostraron 11 puntos débiles, y la base de desarrollo tenía una compra registrada dos veces.

### Porqué

Evitar XSS, errores por datos incompletos y documentos duplicados.

### Descripción

- IA: se validan proveedor, módulo, respuesta y SQL generado, y la pantalla de documentos llama a la ruta correcta.
- Facturación: se anuló el documento duplicado revirtiendo su pago, su movimiento y su stock; ahora la base impide repetir tipo, documento, proveedor y número.

## Contenido del cambio

Detalle técnico y pendientes en `docs/history/2026-12-01_ia-module-duplicado-factura-y-tokens--developer.md`.
