---
title: "Revisión de las pruebas de salida de correo"
tags:
  - testing
  - seguridad
---

# Revisión de las pruebas de salida de correo

## Descripción

### Contexto

La revisión de la cuarta entrega detectó campos de los correos sin comprobar.

### Porqué

Una prueba que no confirma que el campo se muestra no demuestra que sea seguro.

### Detalle

Se atacan ahora todas las plantillas de duda; ninguna mostró contenido sin neutralizar.

## Contenido del cambio

Apareció un fallo menor: un nombre de plantilla terminado en salto de línea supera la validación del nombre.

No se ha modificado el código de la aplicación.
