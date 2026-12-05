---
title: "Gestión de cron: historial de ejecuciones"
tags:
  - cron
  - informe
  - backoffice
---

# Gestión de cron: historial de ejecuciones

## Resumen

Se añade el informe "Cron - Ejecuciones": historial filtrable de las ejecuciones de los crons, con carga incremental y detalle de cada ejecución.

## Descripción

### Contexto

El módulo `cron` ya tenía instalador, runner y helpers. Faltaba una pantalla para ver qué se ejecutó, cuándo y con qué resultado.

### Porqué

Poder auditar el historial (cron o manual, correcto, error, omitido o tiempo agotado) sin acceder a la base de datos.

### Descripción

- Controlador `cronEjecuciones` (Informe, solo lectura) y cuatro vistas: filtro, tabla, filas incrementales y detalle.
- Filtros: módulo, job, estado, origen y rango de inicio (por defecto, últimos 7 días). Los valores inválidos o repetidos como lista se rechazan con 400.
- La tabla muestra Inicio, Job y módulo, Origen, Usuario (Sistema si lo lanzó el cron), Estado como insignia, Duración y Mensaje truncado a 100 caracteres; el detalle muestra el mensaje completo escapado.
- Suite de pruebas `cronEjecucionesTesting` (110 casos sin BD).

## Contenido del cambio

El historial se consulta desde el menú de administración, por bloques, y no permite modificar nada. Pendiente de validar en un entorno con base de datos: ejecución real de las consultas y la suite por `sistemaTesteos`.
