---
title: "Subida de archivos: correcciones"
tags:
  - plataforma
  - archivos
---

# Subida de archivos: correcciones

## Resumen

Vuelve a activarse el selector de archivos múltiples y los archivos en Base64 ya se guardan al crear un registro.

## Descripción

### Contexto

El selector mostraba solo el campo básico del navegador, y un archivo en Base64 enviado al crear se perdía sin aviso.

### Porqué

Son fallos generales de la plataforma, detectados al preparar los adjuntos del CRM.

### Descripción

Se corrigieron ambos en la parte común.

## Contenido del cambio

Los formularios con subida de archivos muestran ahora el selector con vista previa.

## Notas

Sin cambios en la base de datos. Conviene revisar en el navegador algún formulario con subida de archivos.
