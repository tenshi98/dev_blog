---
title: "Helper de expresiones cron"
tags:
  - cron
  - php
---

# Helper de expresiones cron

## Resumen

Nuevo helper `InternalFunctionsCronExpresion` del módulo `cron`: valida expresiones de 5 campos, calcula la próxima ejecución y ofrece presets, sin tocar la base de datos.

## Descripción

### Contexto

El módulo `cron` aún no existía; el proyecto `gestion-cron` lo define por especificación.

### Porqué

La gestión de crons necesita validar y programar expresiones de forma segura y determinista.

### Descripción

Se creó la clase con `expandir`, `proxima`, `validar` y `presets`, más una suite de 64 casos (rangos, pasos, listas, domingo como 0 o 7, regla día/semana, fin de mes y año, cambio de hora). `php -l` limpio y suite en verde por arnés CLI.

## Contenido del cambio

Se admiten `*`, números, rangos, pasos y listas; se rechazan nombres y alias. `0 0 31 2 *` se detecta como "nunca se ejecuta".

## Notas

Sin breaking changes ni acción requerida.
