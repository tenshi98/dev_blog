---
title: "Asistente de correos: vista previa del Panel más segura"
tags:
  - asistente-correos
  - panel
  - seguridad
---

# Asistente de correos: vista previa del Panel más segura

## Resumen

La vista previa de un envío simulado ya no puede redirigir la página ni leer una ruta con byte nulo al final.

## Descripción

### Contexto

Las pruebas encontraron que un correo con una etiqueta de redirección escrita de forma retorcida se saltaba el filtro, y que una ruta con un carácter nulo al final mostraba el archivo en vez de dar error.

### Porqué

La vista previa muestra HTML que no controlamos; el filtro debía ser a prueba de variantes.

### Descripción

Ahora se eliminan todas las etiquetas de configuración de la página (`meta` y `base`) del correo antes de mostrarlo, y una ruta con byte nulo responde «no disponible».

## Contenido del cambio

Solo el controlador del Panel y sus registros.
