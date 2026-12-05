---
title: "Asistente de correos: revisión de las Reglas por automatización"
tags:
  - asistente-correos
  - revision
---

# Asistente de correos: revisión de las Reglas por automatización

## Descripción

Se revisó la pestaña Reglas de la ficha de una automatización (personalizar una regla y volver a la base) y se dio por cerrada la tarea TASK-016. No se encontraron fallos graves.

Se comprobó que cada personalización se identifica por automatización y clave (nunca por un id enviado por el cliente), que la regla base global no se puede borrar desde esta pantalla, que los envíos llevan protección CSRF (también el borrado), que los textos se muestran escapados, que guardar y restaurar bloquean la automatización y revierten ante cualquier fallo y que la auditoría no guarda el contenido. Las 277 pruebas del módulo pasan sin alterar la base de datos. Queda una nota documental menor: la especificación de la API debe reflejar el id cifrado y los errores 400/404 de estas rutas.
