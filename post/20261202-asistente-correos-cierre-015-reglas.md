---
title: "Asistente de correos: revisión de las Reglas globales"
tags:
  - asistente-correos
  - revision
---

# Asistente de correos: revisión de las Reglas globales

## Descripción

Se revisó la pantalla de Reglas del agente (lista, ver, editar, historial y restaurar versión) y se dio por cerrada la tarea TASK-015. No se encontraron fallos graves.

Se comprobó que los identificadores viajan cifrados, que los envíos llevan protección CSRF, que los textos se muestran escapados, que guardar y restaurar bloquean la regla y revierten ante cualquier fallo, que solo se pueden restaurar versiones de la misma regla global y que la auditoría no guarda el contenido. Las 236 pruebas del módulo pasan. Queda una nota documental menor: la especificación de la API debe reflejar el id cifrado y los errores 404/400 de estas rutas.
