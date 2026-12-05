---
title: "Asistente de correos: meta CSP en las vistas previas de Plantillas"
tags:
  - asistente-correos
  - seguridad
---

# Asistente de correos: meta CSP en las vistas previas de Plantillas

## Resumen

Los iframes de vista previa de Plantillas (global, edición y pestaña de la ficha) llevan ahora un meta CSP dentro del `srcdoc` y sin `<base>`/`<meta>`, igual que el Panel.

## Descripción

### Contexto

El atributo `csp` del iframe solo lo respeta Chromium.

### Porqué

Aplicar la misma política en todos los navegadores sin duplicar lógica.

### Detalle

Helper `InternalFunctionsAsistenteCorreosPlantillas::armarSrcdocHtml`, usado por el Panel, `Plantillas::View` y los `Previsualizar` de Plantillas y PlantillasAuto. `sandbox=""` y `csp` se conservan.
