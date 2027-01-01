---
title: "Recursos Humanos: hora de la plataforma en la asistencia"
tags:
  - recursos-humanos
  - asistencia
---

# Recursos Humanos: hora de la plataforma en la asistencia

## Resumen

El cálculo de asistencia usa siempre la hora de la plataforma, aunque el sitio que lo llame esté en otra zona.

## Descripción

### Contexto

Revisión de los helpers de jornada y asistencia, todavía sin pantallas que los usen.

### Porqué

Un sitio sin zona fijada habría guardado las marcas con horas desplazadas.

### Descripción

Se fija la zona en los helpers, se corrige el resumen de los feriados sin turno y se abre la consulta de la jornada de un trabajador para el cron y la app.

## Contenido del cambio

- Las marcas se guardan en hora de Chile.
- Un feriado sin turno, marcas ni permiso ya no genera resumen.
- El recálculo informa un error si no pudo guardar.

## Notas

Sin breaking changes ni acción requerida.
