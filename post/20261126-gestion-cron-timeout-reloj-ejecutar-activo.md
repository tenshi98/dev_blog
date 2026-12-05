---
title: "Cron: timeout por tiempo de reloj y Ejecutar ahora solo para jobs activos"
tags:
  - cron
  - gestion-cron
  - runner
---

# Cron: timeout por tiempo de reloj y Ejecutar ahora solo para jobs activos

## Descripción

### Contexto
El límite de tiempo de cada cron usaba `set_time_limit`, que en Linux mide CPU y no tiempo real: un cron dormido o esperando la base de datos nunca vencía. Además `pcntl` no está disponible en el contenedor.

### Qué cambia
- Cada cron corre ahora en un proceso hijo (`php admin/cron.php --job=<id>`). El runner lo vigila y, si supera su timeout de reloj, lo termina (SIGTERM y luego SIGKILL) y deja la ejecución en "Tiempo agotado", liberando el candado sin solapes. Si `proc_open` no está disponible, la ejecución queda en Error y el cron no se ejecuta.
- "Ejecutar ahora" exige que el cron esté activo (400 "Active el cron para ejecutarlo") y el botón desaparece en los inactivos.
- Se documenta que `cronRunner` usa `MySQL_ADMIN` por ser un runner CLI sin módulo ni sesión.

### Detalle
El hijo no recibe ruta ni clase: relee la ejecución reclamada de la base de datos y valida la ruta con `realpath` como antes. Detalle técnico y pruebas en `docs/history/2026-11-26_gestion-cron-timeout-reloj-ejecutar-activo--developer.md`.
