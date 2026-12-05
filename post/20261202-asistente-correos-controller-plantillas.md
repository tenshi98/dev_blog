---
title: "Asistente de correos: controlador de Plantillas globales"
tags:
  - asistente-correos
  - plantillas
---

# Asistente de correos: controlador de Plantillas globales

## Descripción

Se añade el controlador `asistenteCorreosPlantillas`, que permite ver, personalizar y previsualizar las 9 plantillas de correo para todas las automatizaciones, volver al archivo base y consultar y restaurar el historial.

Cada guardado conserva el contenido anterior como versión (las 50 últimas por plantilla) dentro de la misma transacción; volver al archivo base y restaurar una versión también guardan antes lo que se reemplaza. El contenido se valida con el helper del módulo (sin scripts ni eventos) y la previsualización no escribe nada. La auditoría registra la plantilla y el tamaño, nunca el texto.

Las vistas correspondientes se entregan en tareas aparte.
