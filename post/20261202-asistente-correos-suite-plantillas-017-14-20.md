---
title: "Asistente de correos: pruebas de las plantillas de correo"
tags:
  - asistente-correos
  - testing
---

# Asistente de correos: pruebas de las plantillas de correo

## Descripción

Nueva suite `asistenteCorreosPlantillasTesting` (TASK-017.14 y 017.20) con 525 casos, todos en verde. Comprueba que personalizar una plantilla crea o reemplaza una sola fila global, que restaurar vuelve al archivo base (y no falla si no hay personalización), que la vista previa no muestra contenido activo ni escribe, y que scripts, atributos de evento, asuntos multilínea y nombres fuera del catálogo se rechazan con 400 sin guardar nada.

También cubre el historial: cada guardado conserva la versión anterior, se guardan como máximo 50, restaurar una versión conserva el contenido actual, y las versiones ajenas o con contenido ya no válido no se restauran. Las pruebas ejecutan el controlador real y dejan la base de datos como la encontraron. No se detectaron defectos.
