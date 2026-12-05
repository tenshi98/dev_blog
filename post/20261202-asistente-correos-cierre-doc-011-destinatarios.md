---
title: "Asistente de correos: la pestaña Destinatarios queda cerrada y documentada"
tags:
  - asistente-correos
  - documentacion
---

# Asistente de correos: la pestaña Destinatarios queda cerrada y documentada

## Resumen

La documentación de la API de Destinatarios ya coincide con lo implementado y la tarea de la pestaña se da por terminada.

## Descripción

### Contexto

La revisión dejó una corrección de documentación pendiente antes de cerrar la pestaña.

### Porqué

La especificación no recogía que todas las operaciones exigen el identificador cifrado de la automatización.

### Descripción

Se actualizó la especificación de la API (identificador de automatización obligatorio, regla de no quitar al último decisor también al editar, error 404 al abrir el alta) y se corrigió la regla de unicidad anotada en las hojas de trabajo.

## Contenido del cambio

Solo documentación; sin cambios de código ni visibles para el usuario.

## Notas

Quedan diferidas mejoras del componente compartido de formularios (escapado de avisos, filtro de teclado en nombres).
