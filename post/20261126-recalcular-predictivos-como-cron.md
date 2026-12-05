---
title: "Los 4 informes predictivos se pueden recalcular desde el cron"
tags:
  - cron
  - informes_predictivos
---

# Los 4 informes predictivos se pueden recalcular desde el cron

## Resumen

Reposición de bodegas, segmentación de clientes, riesgo de cancelación y uso anómalo de tokens ya exponen su recálculo como un cron, sin cambiar el botón Recalcular.

## Descripción

### Contexto

El recálculo solo se lanzaba a mano desde cada informe. El nuevo módulo de gestión de cron necesita ejecutarlo sin sesión de usuario.

### Detalle

- Cada informe tiene un método `RecalcularCron` con el mismo cálculo; `Recalcular` lo reutiliza y responde igual que antes.
- Cada módulo tiene su carpeta `cron/` (protegida con `.htaccess`) con su archivo cron: recalcular reposición (dom 03:00), segmentación (dom 03:30), riesgo de cancelación (dom 04:00) y uso anómalo (dom 04:30). Nacen inactivos hasta activarlos desde la gestión de cron.
- Pendiente: casos de prueba específicos y prueba de extremo a extremo en dev.
