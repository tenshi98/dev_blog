---
title: Captcha opcional, geolocalización cacheada y slugs con F3
tags:
  - F3
  - Seguridad
  - Login
---

# Captcha opcional, geolocalización cacheada y slugs con F3

## Resumen

El login puede mostrar un captcha (apagado por defecto), la geolocalización por IP se guarda una hora y los slugs usan el generador de Fat-Free.

## Descripción

### Contexto
Continuación de la integración de funciones de Fat-Free en la plataforma.

### Porqué
Reducir consultas externas en cada intento de login, endurecer el acceso y reutilizar código del framework.

### Descripción
Nuevo captcha con `\Image::captcha`, caché propia para la geolocalización, respaldo con `\Web\Geo` y slugs con `\Web::slug`.

## Contenido del cambio

Activar el captcha es cuestión de cambiar un valor de configuración. Las cachés y logs existentes no cambian de ruta ni formato.

## Notas

Sin breaking changes ni acción requerida.
