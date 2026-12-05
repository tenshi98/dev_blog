---
title: "Asistente de correos: spec del Panel al día"
tags:
  - asistente-correos
  - documentacion
---

# Asistente de correos: spec del Panel al día

## Descripción

La especificación de la pestaña Panel describe ahora el comportamiento real: la vista previa de un envío exige el identificador cifrado de la automatización además del envío, los códigos de error (400, 404, 405, 500) de cada acción, y cómo se arma la vista previa aislada (sin `<meta>` ni `<base>`, con política de contenido propia y tope de 1 MB).

La tarjeta de costo compara con el tope de cada automatización, no con el global, para no exponer el gasto agregado de otras. También se anotó como seguimiento que los enlaces «Ver informe completo» funcionarán cuando existan los informes (TASK-020 a TASK-024).
