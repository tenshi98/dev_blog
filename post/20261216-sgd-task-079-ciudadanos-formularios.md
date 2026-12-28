---
title: "Formularios de trámite del portal ciudadano"
tags:
  - sistema-gestion-documental
  - ciudadanos
  - formularios
---

# Formularios de trámite del portal ciudadano

## Resumen
La institución ya puede crear y configurar los formularios de trámite que usarán los ciudadanos.

## Descripción

### Contexto
El portal ciudadano ofrece trámites; cada trámite es un formulario que el ciudadano llena y al que adjunta archivos.

### Porqué
La institución necesita decidir, trámite por trámite, qué tipo de documento se genera, qué área lo recibe y qué archivos se aceptan.

### Descripción
Nueva pantalla de formularios con listado, búsqueda, ficha con edición y pestaña de campos. Se fija el tamaño máximo por archivo (hasta 50 MB), el total (hasta 200 MB) y las extensiones permitidas, sin admitir ejecutables ni scripts. Un formulario con solicitudes no se puede borrar: se inactiva. Incluye pruebas automáticas (343 casos, sin fallos).

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-079-ciudadanos-formularios--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador. La pestaña de campos queda operativa con TASK-080.
