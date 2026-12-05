---
title: "Asistente de correos: controlador de reglas por automatización"
tags:
  - asistente-correos
  - reglas
---

# Asistente de correos: controlador de reglas por automatización

## Descripción

Se añade el controlador de la pestaña Reglas de cada automatización. Muestra, para cada una de las 7 reglas, la versión que realmente aplica (la propia de la automatización o, si no la tiene, la base global) y si está personalizada.

Guardar crea o reemplaza la versión propia de esa automatización, validándola igual que las reglas globales. Restaurar borra solo la versión propia y la regla vuelve a valer la base; la base global nunca se modifica desde aquí. La auditoría registra la regla y el tamaño, nunca el texto. Las vistas se entregan en tareas aparte.
