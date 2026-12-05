---
title: "Asistente de correos: pestaña Plantillas por automatización"
tags:
  - asistente-correos
  - plantillas
---

# Asistente de correos: pestaña Plantillas por automatización

## Resumen

Cada automatización puede personalizar sus plantillas de correo, con vista previa y restauración a la versión heredada.

## Descripción

### Contexto

La ficha de la automatización ya tenía la pestaña Plantillas en el layout, pero sin controlador ni vistas. Existían las plantillas globales y la pestaña de reglas, que siguen el mismo patrón.

### Porqué

Permitir que una automatización use un texto de correo propio sin afectar a las demás.

### Descripción

Cada plantilla se resuelve en tres capas: la propia de la automatización, la global y el archivo base. Guardar crea o reemplaza la propia; restaurar la borra y vuelve a regir la global o la base. La vista previa usa datos de ejemplo y la marca de la automatización, sin guardar nada, y se muestra en un iframe aislado. El contenido se valida (sin scripts, sin atributos `on*`, asunto de una línea) antes de guardar o previsualizar. Incluye una suite de 446 pruebas en verde.

Detalle técnico: `docs/history/2026-12-03_asistente-correos-plantillas-auto-018--developer.md`.
