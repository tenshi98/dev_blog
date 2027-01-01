---
title: "Recursos Humanos: API para la app de asistencia"
tags:
  - recursos-humanos
  - asistencia
---

# Recursos Humanos: API para la app de asistencia

## Resumen

Nueva API para marcar asistencia desde el teléfono con la cuenta del portal. Los turnos ya empezados dejan de poder cambiarse.

## Descripción

### Contexto

No había un sitio para la app, y editar un turno empezado cambiaba días pasados.

### Porqué

Los trabajadores necesitan marcar desde el teléfono, y la asistencia ya transcurrida no debe reescribirse.

### Descripción

Se creó `sites_portal_trabajadores_aplication` y se restringió la edición en Turnos. Detalle en
`docs/history/2026-12-31_rrhh-task-035-api-app-turnos-empezados--developer.md`. Las suites están escritas, sin ejecutar.

## Contenido del cambio

La app permite entrar, marcar (también sin señal) y consultar marcas y resumen. Las marcas no se pueden modificar.
Para cambiar el turno de alguien que ya lo empezó se crea una asignación nueva.

## Notas

El administrador debe crear el usuario MySQL (`app_trabajadores_usuario.sql`), configurar el `.env` del sitio, publicar
solo `public/` por HTTPS y encender la app en Configuración de Personas.
