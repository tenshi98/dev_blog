---
title: "Índice de búsqueda del módulo documental"
tags:
  - sistema-gestion-documental
  - documental
  - busqueda
---

# Índice de búsqueda del módulo documental

## Resumen
El módulo documental ya tiene el componente que mantiene el índice de búsqueda y consulta documentos por palabras o frase exacta con filtros, respetando quién puede ver cada documento.

## Descripción

### Contexto
La tabla del índice existía desde la ampliación del instalador, pero nada la llenaba ni la consultaba.

### Porqué
El pliego exige buscar por asunto, contenido, remitente y destinatario, con frase exacta y filtros, sin que nadie vea documentos ajenos.

### Descripción
`FunctionsDocumentalIndice` normaliza el texto (sin acentos ni mayúsculas), indexa cada documento (el cuerpo solo si el contenido está activo y el documento no es confidencial), lo quita al anular o eliminar, busca con paginación incremental y reconstruye el índice por lotes reanudables. Detalle técnico en `docs/history/2026-12-14_sgd-task-059-helper-documental-indice--developer.md`.

## Contenido del cambio
Una suite de 169 casos cubre el comportamiento, incluida la frase exacta literal y el aislamiento entre usuarios. Las pantallas y el cron de reconstrucción llegan en las tareas siguientes.
