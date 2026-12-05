---
title: "Gestión de cron: listado y administración de jobs"
tags:
  - cron
  - backoffice
  - crud
---

# Gestión de cron: listado y administración de jobs

## Resumen

Nuevo controlador `cronJobs` del módulo `cron`: lista los jobs descubiertos en las carpetas `<modulo>/cron/`, permite verlos, editar su frecuencia y timeout, activarlos o desactivarlos, encolar una ejecución manual y sincronizar las carpetas.

## Descripción

### Contexto

El motor de cron (runner, escáner, helper de expresiones e installer) ya existía, pero no había pantalla para administrar los jobs.

### Porqué

Los jobs nacen del escaneo de carpetas, así que el operador necesita decidir cuáles activar, con qué frecuencia y poder lanzarlos a mano, sin tocar el servidor.

### Descripción

Se creó `admin/app/modules/cron/controller/cronJobs.php` (CRUD Normal sin alta ni borrado, ADR-0026) y sus cinco vistas. El listado filtra por módulo, estado y texto; los jobs huérfanos (archivo desaparecido) se muestran atenuados y sin acciones. Activar o desactivar y editar exigen nivel 2; ejecutar ahora y sincronizar, nivel 3. "Ejecutar ahora" solo encola la petición: la procesa `admin/cron.php` en el siguiente minuto. Una suite `cronJobsTesting` cubre estructura, rutas, validaciones y render de vistas.

## Contenido del cambio

El operador ve la tabla de jobs con su última y próxima ejecución, edita la expresión cron con presets (cada N minutos, horaria, diaria, semanal) o vuelve a la expresión por defecto, y sincroniza las carpetas con un botón.

## Notas

Sin breaking changes. Requiere instalar el módulo `cron` en el entorno para usar las pantallas; la suite por `sistemaTesteos` queda pendiente hasta entonces.
