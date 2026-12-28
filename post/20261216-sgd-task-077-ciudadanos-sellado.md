---
title: "Apertura de solicitudes selladas del portal"
tags:
  - sistema-gestion-documental
  - ciudadanos
  - seguridad
---

# Apertura de solicitudes selladas del portal

## Resumen
El backoffice ya puede abrir los datos y archivos que el portal ciudadano guarda sellados.

## Descripción

### Contexto
El portal ciudadano guarda lo que envían los ciudadanos de forma que ni el propio portal puede leerlo después.

### Porqué
La institución necesita leer esas solicitudes para aceptarlas o rechazarlas, sin que el portal público tenga acceso a la clave secreta.

### Descripción
Se añade un componente que obtiene las claves a partir de la clave maestra del sistema y abre los datos sellados. Rechaza cualquier dato alterado, archivos fuera de la carpeta del portal y archivos más grandes de lo permitido. Incluye pruebas automáticas (45 casos, sin fallos).

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-077-ciudadanos-sellado--developer.md`. Verificado por CLI; no desde la UI de pruebas.
