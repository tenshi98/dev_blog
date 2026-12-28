---
title: "Bodegas y campañas sin módulos opcionales"
tags:
  - modularidad
  - fix
---

# Bodegas y campañas sin módulos opcionales

## Resumen

Bodegas funciona sin Facturación. El recálculo programado de Campañas se omite si faltan Cotizaciones o Reservas de Servicios.

## Descripción

### Contexto

Ambos módulos consultaban tablas de módulos que pueden no estar instalados.

### Porqué

Instalar un subconjunto de módulos no debe provocar errores.

### Descripción

Se condicionan las consultas y filtros de documentos en Bodegas, se desactiva el uso de bodega desde documentos sin Facturación y el cron de Campañas queda como omitido.

## Contenido del cambio

Cada instalación puede llevar solo los módulos que usa.

## Notas

Subir los cuatro archivos. Los usuarios con sesión abierta deben volver a iniciarla.
