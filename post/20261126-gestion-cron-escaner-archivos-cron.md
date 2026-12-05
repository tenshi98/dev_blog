---
title: "Gestión de cron: escáner de archivos cron"
tags:
  - cron
  - gestion-cron
---

# Gestión de cron: escáner de archivos cron

## Descripción

### Contexto

El módulo de gestión de cron necesita saber qué tareas existen. Cada módulo podrá dejar un archivo `<modulo>/cron/<Clase>Cron.php` que declara su nombre, su expresión y su tiempo máximo.

### Qué se hizo

Se creó el helper `InternalFunctionsCronEscaner`, que busca esos archivos, comprueba que cumplen el contrato y devuelve los válidos y los inválidos sin detenerse ante el primer fallo. También valida con `realpath` la ruta guardada antes de ejecutar, para que no se pueda cargar nada fuera de la carpeta `cron/` del módulo. No usa base de datos y no ejecuta ninguna tarea.

### Pruebas

Se añadió una suite con casos de descubrimiento, validación y seguridad (rutas con `..`, enlaces simbólicos, clases que imprimen salida o lanzan excepciones). Corre en verde con un arnés de línea de comandos; falta ejecutarla desde el sistema de testeos cuando el módulo `cron` esté instalado.

Registro técnico: `docs/history/2026-11-26_gestion-cron-task-003-escaner--developer.md`.
