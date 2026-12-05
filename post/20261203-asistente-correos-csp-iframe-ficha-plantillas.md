---
title: "Asistente de correos: CSP en la vista previa de Plantillas de la ficha"
tags:
  - asistente-correos
  - seguridad
---

# Asistente de correos: CSP en la vista previa de Plantillas de la ficha

## Resumen

El iframe de vista previa de la pestaña Plantillas de la ficha de la automatización ahora lleva la misma política CSP que el Panel y las vistas globales de Plantillas.

## Descripción

### Contexto

El endurecimiento del mismo día cubrió dos vistas y dejó fuera esta.

### Porqué

Mantener el mismo aislamiento en todas las vistas previas de plantillas.

### Detalle

`csp="default-src 'none'; style-src 'unsafe-inline'; img-src data:; form-action 'none'; base-uri 'none'"` en `#PrevisualizarPlantillaHtml`.
