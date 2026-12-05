---
title: "Asistente Correos: informe de Dudas con exportación a Excel"
tags:
  - Asistente Correos
  - Informes
  - Excel
---

# Asistente Correos: informe de Dudas con exportación a Excel

## Resumen

El módulo Asistente Correos tiene su primer informe: Dudas. Permite filtrar las dudas que el asistente envía a las personas responsables, ver el detalle de cada una y descargar el resultado en un archivo Excel.

## Descripción

### Contexto

El asistente consulta a un destinatario cuando no puede decidir solo (un lugar, un dato, una carga). Hasta ahora no había forma de revisar esas dudas ni sus respuestas desde el backoffice.

### Porqué

Quien administra el asistente necesita saber qué se preguntó, a quién, cuándo y qué se respondió, y detectar enlaces vencidos sin respuesta. Los widgets del panel enlazarán a este informe ya filtrado.

### Descripción

Se creó el informe de solo lectura con filtros por automatización, estado, tipo, enlace vencido y rango de fechas (en la hora local de cada automatización), carga incremental de resultados, detalle en ventana modal y botón de exportación a Excel con los filtros vigentes. El enlace secreto de cada duda nunca se muestra ni se exporta.

## Contenido del cambio

- Pantalla de filtro y tabla con carga de más filas bajo demanda; las horas se muestran en la zona de la automatización.
- Un enlace a la pantalla puede traer filtros precargados (por ejemplo, solo dudas con enlace vencido) y lanza la búsqueda.
- Detalle de la duda con candidatos sugeridos y respuesta recibida, todo el texto externo escapado.
- Exportación a `.xlsx` con 11 columnas fijas, límite de 10 exportaciones por minuto por usuario y tope de filas.
- 242 pruebas automáticas del informe en verde.

## Notas

Sin breaking changes. Para ver la pantalla, el usuario necesita el permiso "Asistente - Dudas". La revisión visual en navegador queda pendiente de que un usuario de pruebas tenga ese permiso.
