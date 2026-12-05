---
title: "El instalador del Asistente IA crea la carpeta de modelos"
tags:
  - asistenteIA
  - instalador
---

# El instalador del Asistente IA crea la carpeta de modelos

## Resumen

Al instalar el módulo Asistente IA se crea automáticamente la carpeta `models/` (con su protección), sin moverla a mano.

## Descripción

### Contexto

La carpeta de modelos locales debía crearse manualmente.

### Porqué

Simplificar la puesta en marcha del módulo.

### Descripción

`InstallModule()` invoca `InternalFunctionsAsistenteIAModelos::ensureProtegida()` al terminar la instalación. Es idempotente; si falla se registra en el log sin revertir la instalación.

## Contenido del cambio

Instalar el módulo deja lista la carpeta `models/` con `.htaccess` (acceso denegado) e `index.html`.
