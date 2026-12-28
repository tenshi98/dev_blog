---
title: "Trámites del portal ciudadano"
tags:
  - sistema-gestion-documental
  - portal-ciudadano
  - tramites
---

# Trámites del portal ciudadano

## Resumen
El ciudadano puede elegir un trámite, completar el formulario, adjuntar sus archivos y consultar el estado de sus solicitudes.

## Descripción

### Contexto
Con la cuenta del ciudadano lista, faltaba la parte que permite presentar trámites.

### Porqué
Las solicitudes llevan datos personales y documentos; deben quedar protegidos desde que llegan y solo el sistema interno puede leerlos.

### Descripción
Se agregó el listado de trámites disponibles, el formulario que se arma según la configuración de cada trámite (con los límites de archivos a la vista), el envío con número de radicado y correo de confirmación, y la página «Mis trámites» con el estado y el motivo si fue rechazada. Los datos y los archivos se guardan sellados. Solo se aceptan PDF, JPG y PNG verificados por su contenido. Incluye pruebas automáticas.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-086-portal-tramites--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
