---
title: "Tareas programadas del módulo documental"
tags:
  - sistema-gestion-documental
  - documental
  - cron
---

# Tareas programadas del módulo documental

## Resumen
El módulo documental ya tiene sus cuatro tareas periódicas: respaldo diario, procesamiento de solicitudes de respaldo, limpieza de respaldos vencidos y reconstrucción semanal del índice de búsqueda.

## Descripción

### Contexto
Los componentes de respaldo e índice existían, pero había que invocarlos a mano.

### Porqué
El pliego exige un respaldo diario y que las solicitudes por periodo se atiendan sin intervención.

### Descripción
Cuatro tareas que descubre el motor cron: respaldo automático del día anterior (02:00), proceso de solicitudes pendientes (cada 5 minutos), limpieza de vencidos (03:00) y reconstrucción del índice (domingo 04:00). Nacen inactivas: el operador las activa desde el módulo cron tras pulsar Sincronizar. Detalle técnico en `docs/history/2026-12-14_sgd-task-061-jobs-cron-documental--developer.md`.

## Contenido del cambio
Una suite de 130 casos cubre cada tarea (ejecución, repetición sin efectos y sin solicitudes) y comprueba que no quedan rastros en la base ni en la carpeta de respaldos.
