---
title: "Revisión de bodegas y facturación"
tags:
  - bodegas
  - facturacion
---

# Revisión de bodegas y facturación

## Resumen

Las operaciones simultáneas no alteran el stock ni duplican documentos. Se encontró un fallo aparte al eliminar productos de un movimiento de bodega.

## Descripción

### Contexto

Se probó qué pasa cuando dos personas modifican lo mismo a la vez.

### Porqué

Para descartar stock incorrecto o documentos repetidos.

### Descripción

- En caso de coincidencia, el sistema rechaza una de las operaciones y los datos quedan correctos.
- Eliminar un producto de un movimiento de bodega falla siempre. Todavía no se corrige.
- Se actualizó una prueba automática de la agenda de reservas.

## Contenido del cambio

Revisión y ajuste de una prueba.

## Notas

La corrección del fallo de bodegas está pendiente.
