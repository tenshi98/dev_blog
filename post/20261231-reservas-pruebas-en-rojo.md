---
title: "Reservas: validaciones y correcciones en espacios y servicios"
tags:
  - reservas
  - correccion
---

# Reservas: validaciones y correcciones en espacios y servicios

## Resumen

Las reservas de espacios y de servicios rechazan datos mal formados, aplican reglas que faltaban y corrigen varios errores de edición e historial.

## Descripción

### Contexto

Varias pruebas automáticas de ambos módulos estaban en rojo.

### Porqué

Había formularios que respondían con error interno y reglas de negocio que no se cumplían.

### Descripción

Se corrigieron controladores, algunas vistas y el bloque de inicio. Detalle en `docs/history/2026-12-31_reservas-pruebas-en-rojo--developer.md`.

## Contenido del cambio

No se asigna un cliente o trabajador inactivo, ni un documento de facturación de otro cliente; los textos opcionales se pueden borrar; cambiar la comuna actualiza el total; el riesgo de cancelación vuelve a distinguir los casos.

## Notas

Sin cambios de base de datos. Algunas operaciones antes admitidas ahora se rechazan.
