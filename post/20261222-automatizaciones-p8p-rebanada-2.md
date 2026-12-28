---
title: "Automatizaciones: ya hay workflows, editor visual e historial de ejecuciones (segunda entrega)"
tags:
  - sdd
  - automatizaciones
  - p8p
  - editor
  - seguridad
---

# Automatizaciones: ya hay workflows, editor visual e historial de ejecuciones (segunda entrega)

## Resumen

Segunda entrega del proyecto Automatizaciones. Sobre el motor, los conectores y el catálogo de la primera entrega, el admin ya permite crear workflows, diseñarlos en un editor visual de nodos conectados, ejecutarlos y consultar su historial. El motor gana programación horaria (Schedule), sub-workflows, workflow de error con aviso por correo y webhook con respuesta. La entrega pasó una revisión independiente y se corrigió con las decisiones del usuario. Falta probar las pantallas en un navegador real, que queda para el cierre del proyecto.

## Descripción

### Contexto

El proyecto `projects/automatizaciones-p8p/` integra P8P en el backoffice con funcionalidad tipo n8n. La primera entrega (`docs/change_logs/20261222-automatizaciones-p8p-rebanada-1.md`) dejó la base. Esta segunda cubre siete tareas: extensiones del motor (TASK-004), Schedule, sub-workflows y workflow de error (TASK-005), webhook (TASK-006), pantalla de workflows (TASK-012), API del editor (TASK-013), editor visual (TASK-014) e informe de ejecuciones (TASK-015).

### Porqué

Con la base ya construida, faltaba lo que un usuario necesita para sacarle partido: diseñar un flujo, probarlo nodo a nodo, ejecutarlo, programarlo y saber qué pasó cuando algo falla, sin que las credenciales ni los datos de las ejecuciones queden expuestos.

### Descripción

- **Motor**:
  - Cada nodo puede reintentar o continuar ante un error; cada ejecución tiene un plazo y, si se agota, se suspende y sigue después sin repetir lo ya hecho.
  - Las variables secretas y los valores de los conectores se enmascaran en las salidas y en las filas de la cola.
  - Se pueden fijar los datos de salida de un nodo para probar sin llamar a servicios externos (solo en ejecuciones manuales).
- **Programación y encadenado**: un nodo Schedule dispara un workflow según una expresión cron, sin duplicar ejecuciones; un workflow puede llamar a otro (con detección de ciclos y límite de profundidad); y un workflow de error se lanza cuando falla uno en producción, con aviso por correo como máximo una vez cada 15 minutos.
- **Webhook**: el nodo recibe una petición externa y puede responder con el resultado de un nodo «Respond to Webhook», dejando lo que venga después para segundo plano. La ruta pública llegará con una próxima tarea.
- **Pantalla de workflows**: lista, ficha y pestañas de Editor, Disparadores y Ejecuciones. Un workflow nuevo nace pausado con un nodo de inicio; al activarlo se valida (un solo inicio, nodos activos, ruta de webhook libre, programación válida); al pausarlo o borrarlo se cancela lo pendiente.
- **Editor visual**: lienzo Drawflow (versión 0.0.60, incluida en el proyecto, sin pasos de compilación) con catálogo de nodos, conexiones por puerto, inspector con parámetros, ajustes y datos, autocompletado de expresiones, probar un nodo, fijar y quitar datos, ejecutar aunque haya cambios sin guardar y seguimiento de las ejecuciones largas.
- **Historial de ejecuciones**: filtros por workflow, estado, modo y fechas; detalle por nodo con entradas y salidas ya enmascaradas; exportación a Excel; **Reejecutar** una ejecución terminada y **Cancelar** una pendiente.
- **Revisión y correcciones** (5 hallazgos medios, 7 bajos y 3 menores, ninguno alto):
  - Ver el historial desde el editor exige ahora también el permiso de Ejecuciones.
  - Una variable secreta corta ya no corrompe la estructura del workflow, y los secretos de menos de 8 caracteres no se enmascaran (el formulario de variables lo avisará).
  - Renombrar o activar un workflow ya no provoca un falso aviso de «otro usuario modificó el workflow»: el conflicto se detecta comparando la estructura guardada.
  - Una ejecución manual que se reanuda en segundo plano respeta los datos fijados.
  - El Respond to Webhook ya no puede fijar `Location`, `Refresh` ni `Content-Security-Policy`.
  - Un doble clic en «Reejecutar» no encola dos ejecuciones, un sub-workflow hereda el plazo del padre, un identificador de conexión malformado da un error claro en vez de un fallo interno y borrar un workflow borra también su memoria de conversación.
  - En expresiones se pueden usar cabeceras con guion, como `{{ini.headers.x-trace}}`.
  - Se cerraron cuatro pendientes de la primera entrega: refresco OAuth que no insiste tras un rechazo definitivo, métodos HTTP declarativos acotados (con PATCH), error claro si falla el cifrado de un conector y rechazo de cabeceras de autenticación con valor fijo en nodos declarativos.
- **Catálogo de desarrollo**: se sincronizaron y activaron los 6 nodos nuevos (Schedule, Execute Workflow y su disparador, Error Trigger, Webhook Trigger y Respond to Webhook). El catálogo tiene 90 nodos, 89 activos.

## Contenido del cambio

Para quien administra el sistema:

- tras actualizar hay que ejecutar «Instalar/Actualizar» del módulo Automatizaciones y, en instalaciones que ya tenían el catálogo, usar «Sincronizar» en Nodos para ver los 6 nodos nuevos (nacen inactivos y se activan desde Nodos);
- aparecen las pantallas «Workflows» y «Ejecuciones», con permisos propios; ver el historial de un workflow desde el editor requiere permiso de Ejecuciones además del de Workflows;
- los scripts de desarrollo del editor están en `tools/automatizaciones/serializacion/` y no se sirven por web.

Todo está probado con pruebas automáticas por línea de comandos: 14 suites del módulo, 6 869 casos, sin fallos. Las pantallas todavía no se han revisado con un navegador real (editor, modales, lienzo, carga al desplazar y exportación a Excel); esa comprobación queda para la Revisión general del proyecto.

## Notas

Sin breaking changes visibles: el módulo es nuevo y lo corregido tras la revisión aún no estaba en uso. Quedan documentados los riesgos conocidos: las ejecuciones suspendidas guardan temporalmente sus salidas sin enmascarar hasta que terminan, el límite de ejecuciones simultáneas es orientativo y el rendimiento del filtro por tipo de disparador se optimizará si hace falta. Pendiente: las rutas públicas (webhook y vuelta de OAuth, que incluirán el endurecimiento de cabeceras), la pantalla de variables, los crons del worker, los widgets, la documentación del módulo y la Revisión general con pruebas en navegador.

Entradas relacionadas:

- `docs/history/2026-12-22_automatizaciones-p8p-rebanada-2--developer.md`
- `docs/history/2026-12-22_automatizaciones-p8p-rebanada-1--developer.md`
- `docs/change_logs/20261222-automatizaciones-p8p-rebanada-1.md`
- `docs/change_logs/20261222-automatizaciones-p8p-spec-sdd.md`
