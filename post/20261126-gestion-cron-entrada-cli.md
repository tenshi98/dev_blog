---
title: "Gestión de cron: entrada CLI del runner"
tags:
  - gestion-cron
  - cron
---

# Gestión de cron: entrada CLI del runner

## Resumen

Nuevo `admin/cron.php` para lanzar el runner desde el crontab, y autoload de las clases de `<modulo>/cron/` en el backoffice.

## Descripción

### Contexto

El runner de crons ya estaba programado pero no tenía forma de ejecutarse.

### Porqué

Para que el sistema pueda lanzarlo cada minuto sin sesión ni navegador.

### Detalle

- `admin/cron.php` solo funciona por consola; por web responde 404 sin ejecutar nada. Devuelve 0 si la tanda termina y 1 si falla el propio runner.
- `admin/public/index.php` carga también la carpeta `cron/` de cada módulo.
- Falta probarlo en dev con una base de datos y un crontab reales.
