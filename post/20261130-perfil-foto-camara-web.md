---
title: "Foto de perfil con cámara web"
tags:
  - perfil
  - frontend
  - camara
---

# Foto de perfil con cámara web

## Resumen

El tab "Cambiar Imagen" del perfil permite ahora tomar la foto con la cámara web, con el mismo recorte que la subida de archivo.

## Descripción

### Contexto

Solo se podía elegir un archivo, recortarlo y subirlo.

### Porqué

Facilitar cambiar la foto desde equipos con cámara, sin afectar a los demás módulos que comparten el widget de imagen.

### Descripción

Nuevo template `formUploadImage_2.php` y método `formUploadIMGCamera()`; el perfil lo usa. El botón "Usar cámara" solo aparece si el navegador la soporta.

## Contenido del cambio

Al pulsar "Usar cámara" se abre una vista previa; "Capturar" lleva la imagen al recortador existente y "Cortar y Subir" la envía como siempre.

## Notas

Sin breaking changes ni acción requerida. La cámara requiere HTTPS (o localhost).
