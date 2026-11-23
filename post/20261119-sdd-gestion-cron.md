---
title: "Especificación del motor de cron (proyecto gestion-cron)"
tags:
  - cron
  - sdd
  - administracion
---

# Especificación del motor de cron (proyecto gestion-cron)

## Resumen

Se escribió la especificación completa de un módulo `cron` para ejecutar tareas programadas desde el backoffice. Todavía no hay código: queda a la espera de aprobación.

## Descripción

### Contexto

Hoy los cálculos predictivos (reposición, segmentación de clientes, riesgo de cancelación, uso anómalo de tokens) solo se recalculan a mano. El futuro CRM necesitará recordatorios, envíos masivos y limpiezas programadas.

### Porqué

Un único crontab del sistema, una vez por minuto, permite que cada tarea se active, desactive y cambie de frecuencia desde la pantalla de administración, sin tocar el servidor.

### Descripción

El proyecto `projects/gestion-cron/` define un runner de línea de comandos (`admin/cron.php`), una tabla de jobs y otra de ejecuciones, un listado de jobs (activar, editar la expresión cron con presets, ejecutar ahora) y un historial con retención. Cada módulo declara sus jobs en un archivo `cron.php`; los cuatro recálculos predictivos serán los primeros. El módulo se excluye del servidor MCP. Se documenta como decisión en `docs/architecture/decisions/0026-motor-cron-manifiesto-por-modulo.md` (propuesta).

## Contenido del cambio

Requisitos, especificaciones (funcional, técnica, base de datos, API, seguridad), arquitectura, 120 tareas atómicas y el esqueleto de validación, además del ADR-0026.

## Notas

Quedan decisiones propias del arquitecto por aprobar (por ejemplo, que "Ejecutar ahora" encole el job en lugar de correrlo en la web y que los jobs iniciales se creen inactivos).
