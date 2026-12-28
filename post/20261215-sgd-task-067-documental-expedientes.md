---
title: "Expedientes: crear, asociar documentos y cerrar"
tags:
  - sistema-gestion-documental
  - documental
  - expedientes
---

# Expedientes: crear, asociar documentos y cerrar

## Resumen
Ya se pueden administrar los expedientes: crear, consultar, editar, filtrar, borrar, asociarles documentos y cerrarlos.

## Descripción

### Contexto
Los documentos de una misma materia se agrupan en expedientes dentro del cuadro de clasificación, pero no había pantalla para gestionarlos.

### Porqué
Hay que poder reunir documentos nuevos o existentes en un expediente y cerrarlo cuando termina, para que empiecen a correr los plazos de conservación de la serie.

### Descripción
Un listado con filtros permite crear expedientes indicando nombre, serie, área y, si se quiere, una plantilla; el sistema asigna el código `SERIE-AAAA-NNNN` y la fecha de apertura. Desde la ficha se edita el nombre, el área y la plantilla, y se cierra el expediente; al cerrar se calcula cuándo vence su retención. Un documento se puede asociar a un expediente existente o a uno nuevo, y queda en el recorrido y la auditoría del documento. Un expediente cerrado no admite más documentos y uno con documentos no se puede borrar.

## Contenido del cambio
Controlador `documentalExpedientes`, 8 vistas y la suite `documentalExpedientesTesting` (424 casos, 0 fallos, ejecutada por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-067-documental-expedientes--developer.md`. No verificado en navegador.
