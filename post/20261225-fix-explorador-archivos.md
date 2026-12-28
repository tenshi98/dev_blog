---
title: "El explorador de archivos queda limitado a su carpeta"
tags:
  - seguridad
  - archivos
---

# El explorador de archivos queda limitado a su carpeta

## Resumen

El explorador ya no permite ver, crear, subir ni borrar fuera de su carpeta.

## Descripción

### Contexto

Las pruebas adversariales mostraron que se podían alterar carpetas de otros módulos.

### Porqué

Proteger los archivos subidos a la plataforma.

### Descripción

El servidor limita cada operación a la carpeta del explorador, aplica el tamaño máximo de subida y rechaza entradas no válidas.

## Contenido del cambio

El botón de borrar vuelve a funcionar. Las subidas de más de 10 MB, con extensión no permitida o con nombre repetido se rechazan.

## Notas

Queda pendiente reforzar el cifrado de los identificadores, porque afecta a enlaces ya enviados por correo.
