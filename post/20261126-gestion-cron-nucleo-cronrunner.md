---
title: "Gestión de cron: núcleo cronRunner"
tags:
  - cron
  - sdd
  - runner
---

# Gestión de cron: núcleo cronRunner

## Resumen

Nace `cronRunner`, el núcleo del módulo `cron`: escanea las carpetas `<modulo>/cron/`, reclama los jobs vencidos con candado y los ejecuta con timeout, registrando cada resultado.

## Descripción

### Contexto

El módulo `cron` tenía ya sus helpers de expresiones y escaneo y su installer, que llamaba a un `cronRunner` todavía inexistente.

### Porqué

Es la pieza que convierte los archivos `*Cron.php` en tareas programables sin acceso al servidor (specs de `projects/gestion-cron/`).

### Descripción

- `cronRunner::sincronizarCarpetas` da de alta los jobs nuevos como inactivos, refresca nombre y descripción de los existentes sin tocar su expresión ni su estado, y marca huérfanos (sin borrar) los que pierden su archivo.
- `cronRunner::tick` expira ejecuciones abandonadas, despacha hasta 20 jobs vencidos con un candado por índice único (un solape queda como Omitido), valida la ruta con `realpath` bajo `modules/<Modulo>/cron/`, ejecuta `Run()` con timeout, cierra el registro y reprograma sin recuperar ejecuciones perdidas.
- Se añade la suite `cronRunnerTesting`.

## Contenido del cambio

Ningún cron puede ejecutar código fuera de su carpeta `cron/`, un fallo de un job no detiene a los demás y el historial se purga a los 90 días.

## Notas

Sin breaking changes ni acción requerida. Falta ejecutar la suite de BD en dev y crear `admin/cron.php` (TASK-008).
