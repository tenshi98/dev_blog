---
title: "Asistente de Correos: archivos privados dentro de su propia carpeta"
tags:
  - asistenteCorreos
  - instalacion
---

# Asistente de Correos: archivos privados dentro de su propia carpeta

## Resumen

Adjuntos, registros y vistas previas del Asistente de Correos se guardan ahora en la carpeta del propio módulo, para que siga siendo instalable como una unidad.

## Descripción

### Contexto

Esos archivos estaban en una carpeta aparte, fuera del módulo.

### Porqué

Mantener todo lo del módulo en un solo lugar.

### Descripción

La ruta pasa a `admin/app/modules/asistenteCorreos/storage/` (protegida con `.htaccess`, excluida del versionado). La instalación crea las carpetas y la desinstalación conserva los datos. Se movieron los archivos existentes; la base de datos no se tocó. Al reinstalar copiando la carpeta del módulo hay que conservar `storage/`. Más información: `docs/history/2026-12-03_asistente-correos-storage-dentro-del-modulo--developer.md`.

## Contenido del cambio

El módulo ya no depende de una carpeta externa para sus archivos privados.
