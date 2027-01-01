---
title: "Recursos Humanos: cálculo de jornada y registro de asistencia"
tags:
  - recursos-humanos
  - asistencia
---

# Recursos Humanos: cálculo de jornada y registro de asistencia

## Resumen

El módulo ya sabe registrar marcas que no se alteran y calcular cada día las horas, el atraso, el exceso y la ausencia. Las pantallas llegan en las siguientes tareas.

## Descripción

### Contexto

Las tablas de asistencia existían sin código que las usara.

### Porqué

Backoffice, portal, app y cron deben aplicar las mismas reglas.

### Descripción

Dos helpers en `vendors/application/functions_commons/`: `FunctionsRrhhJornada`, de cálculo puro, y `FunctionsRrhhAsistencia`, que inserta marcas, verifica su código y recalcula el resumen diario. Probados con 18 pruebas automáticas.

## Contenido del cambio

- Una marca nunca se rechaza por ubicación, turno, permiso o mes cerrado.
- Reenviar una marca no la duplica.
- Un turno de noche cuenta en el día en que empieza y los cambios de hora no alteran las horas.

## Notas

Sin breaking changes ni acción requerida.
