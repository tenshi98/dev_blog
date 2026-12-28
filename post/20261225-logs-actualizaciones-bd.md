---
title: "Visor de logs y actualizador de base de datos"
tags:
  - plataforma
  - base-de-datos
  - logs
---

# Visor de logs y actualizador de base de datos

## Resumen

El menú Plataforma suma dos opciones para el superadministrador: consultar los logs del sistema e instalar los cambios de base de datos con un botón.

## Descripción

### Contexto

Para leer un log había que entrar al servidor, y los archivos se acumulaban sin límite. Los cambios de base de datos se ejecutaban a mano en producción.

### Porqué

Un cambio de base de datos olvidado hace fallar las pantallas que dependen de él.

### Descripción

El visor lista los logs del más nuevo al más antiguo y los abre en una ventana. Una tarea diaria puede borrar los que superan 60 días.

El actualizador lee los cambios que llegan con cada versión, explica qué hace cada uno y permite instalarlos uno a uno o todos juntos. Detalle en `docs/history/2026-12-25_logs-actualizaciones-bd--developer.md`.

## Contenido del cambio

- Cada actualización indica su módulo; si no está instalado, el botón queda deshabilitado.
- Lo ya instalado no se puede repetir y muestra la fecha y el usuario.
- Los cambios que eliminan datos se marcan y piden confirmación.
- Si una actualización falla, se detiene, explica el error y sigue pendiente.

## Notas

- Sin breaking changes.
- Acción requerida: en Cron - Jobs, sincronizar y activar "logsPurgaCron" para que se borren los logs antiguos.
- Respaldar la base antes de instalar actualizaciones en producción.
