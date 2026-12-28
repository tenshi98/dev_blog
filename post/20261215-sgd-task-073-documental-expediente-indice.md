---
title: "Expediente, descriptores e índice de búsqueda desde la redacción"
tags:
  - sistema-gestion-documental
  - documental
  - expedientes
  - busqueda
---

# Expediente, descriptores e índice de búsqueda desde la redacción

## Resumen
Desde la ficha del documento ahora se puede asociar un expediente y completar los descriptores del tipo, y la búsqueda encuentra los documentos apenas se guardan o envían.

## Descripción

### Contexto
La ficha del documento no permitía vincularlo a un expediente ni cargar los descriptores del tipo, y la búsqueda no se actualizaba sola al redactar o enviar.

### Porqué
Los documentos deben quedar archivados en su expediente, con los datos propios de su tipo, y ser encontrables de inmediato.

### Descripción
La ficha tiene una pestaña «Expediente» (para quien tiene permiso de edición sobre expedientes): se elige uno abierto con búsqueda o se crea uno nuevo con su serie y área, sin recargar la pantalla. El formulario de edición muestra los descriptores del tipo elegido; los obligatorios impiden enviar el documento mientras falten. Al guardar, enviar o eliminar un borrador, la búsqueda se actualiza.

## Contenido del cambio
Cambios en los controladores `documentalDocumentos` y `documentalDocumentosAcciones`, la vista nueva `documentalDocumentos-Resumen-Expediente.php` y ajustes en la ficha, con pruebas nuevas (0 fallos, por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-073-documental-expediente-indice--developer.md`. No verificado en navegador.
