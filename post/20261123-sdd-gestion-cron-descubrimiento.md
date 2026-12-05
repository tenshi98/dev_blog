---
title: "Los crons se descubren por carpeta (proyecto gestion-cron)"
tags:
  - cron
  - sdd
  - administracion
---

# Los crons se descubren por carpeta (proyecto gestion-cron)

## Resumen

Se revisó la especificación del módulo `cron`: cada tarea programada vive ahora en la carpeta `cron/` de su propio módulo y el sistema la encuentra escaneando esas carpetas. Sigue sin haber código: todo queda a la espera de aprobación.

## Descripción

### Contexto

La primera versión de la especificación pedía que cada módulo declarase sus tareas en un archivo `cron.php`, sembrado por el instalador de cada módulo, y usaba tablas con prefijo `core_`.

### Porqué

Se buscaba que cada tarea funcione de forma autónoma desde su carpeta, sin acoplar los instaladores de los módulos al motor, y que el módulo encaje con las convenciones actuales: tablas `cron_jobs` y `cron_ejecuciones`, y exclusión del servidor MCP a través de la lista de módulos de `tokens_listado`.

### Descripción

Cada tarea es un archivo `<modulo>/cron/<Nombre>Cron.php` con una clase que describe la tarea y un método `Run()`. El botón "Sincronizar" y el instalador del módulo `cron` escanean las carpetas: las tareas nuevas entran inactivas, y las que desaparecen quedan marcadas como huérfanas e inhabilitadas sin perder su historial. La ruta de cada archivo se guarda en la base de datos y se valida antes de ejecutarla; el proceso que corre cada minuto no escanea nada. Los cuatro recálculos predictivos serán las primeras tareas. La decisión está en `docs/architecture/decisions/0026-motor-cron-descubrimiento-por-carpeta.md` (propuesta), que reemplaza a la versión anterior.

## Contenido del cambio

Requisitos, especificaciones, arquitectura y 121 tareas atómicas actualizados en `projects/gestion-cron/`, ADR-0026 renombrado y reescrito, y registro técnico en `docs/history/2026-11-23_sdd-gestion-cron--architect.md`.

## Notas

Al guardar `cron` en la lista de módulos excluidos de `tokens_listado`, también desaparece de la matriz de permisos de tokens. El proyecto `crm` conserva todavía la premisa antigua y se ajustará aparte.
