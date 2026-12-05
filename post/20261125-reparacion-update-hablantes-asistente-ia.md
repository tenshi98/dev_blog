---
title: "Reparación de la migración de hablantes S1/S2 a A/B"
tags:
  - asistenteIA
  - asistente_ia_v2
  - instalador
---

# Reparación de la migración de hablantes S1/S2 a A/B

## Resumen

El instalador del Asistente IA vuelve a convertir los hablantes antiguos `S1` y `S2` en `A` y `B` en los turnos de conversaciones y del traductor.

## Descripción

### Contexto

Esa migración se había dado por hecha el 2026-11-23, pero había desaparecido del instalador y una prueba lo detectó.

### Cambio

«Actualizar Modulo» ejecuta de nuevo cuatro actualizaciones que cambian `S1` por `A` y `S2` por `B`. Pueden ejecutarse varias veces: a partir de la segunda no modifican filas.

### Pendiente

Ejecutar «Actualizar Modulo» en la base de datos; no se ha probado contra una BD real.
