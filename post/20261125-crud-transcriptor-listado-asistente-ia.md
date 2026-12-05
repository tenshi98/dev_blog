---
title: "Listado de transcripciones en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Listado de transcripciones en el Asistente IA

## Resumen

El Asistente IA tiene ya el mantenedor de transcripciones: crear, ver, editar, borrar, filtrar y exportar a TXT, SRT o VTT.

## Descripción

### Contexto

El Transcriptor necesitaba un listado donde guardar y gestionar las transcripciones de archivos de audio antes de construir su pantalla de sesión.

### Porqué

Preparar la gestión de datos del Transcriptor siguiendo el mismo patrón que el resto de listados del módulo: cada persona ve y edita solo sus transcripciones y quien tiene el nivel más alto puede ver y borrar todas.

### Detalle

- Nuevo permiso «Asistente IA - Transcriptor de archivos» con sus rutas, que se activan al ejecutar «Actualizar Modulo».
- Listado con filtro por título e idioma, carga incremental, formulario de alta y edición, y borrado que elimina también los segmentos.
- El detalle muestra los datos y los segmentos y ofrece tres enlaces de descarga (TXT, SRT y VTT).
- Incluye una suite de pruebas no destructivas. Aún no se ha probado contra una base de datos real ni en el navegador.
