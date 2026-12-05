---
title: Gestión documental: adaptada a Chile y especificación aprobada
tags:
  - Gestión documental
  - Especificación
  - SDD
  - Chile
---

# Gestión documental: adaptada a Chile y especificación aprobada

## Resumen

El sistema de gestión documental se adaptó a Chile (hora de Santiago, RUT chileno, fechas locales), el portal ciudadano usará el captcha de imagen que ya tiene la plataforma, y la especificación quedó aprobada. Todavía no se programa nada.

## Descripción

### Contexto

La especificación del sistema documental se había escrito con horas y documentos de identidad de otro país y con un captcha de preguntas aritméticas propio.

### Porqué

El usuario pidió que todo se valide con horas chilenas y RUT chilenos, pidió reutilizar lo que ya existe para el captcha y aprobó las decisiones pendientes.

### Descripción

La hora por defecto es la de Santiago, con el cambio de horario de verano resuelto por el servidor, y las fechas se muestran como día-mes-año con hora de 24 horas. Ciudadanos y firmantes externos se identifican con su RUT, que se valida con su dígito verificador (con o sin puntos y guion, con K), o con pasaporte si son extranjeros; hay una sola función reutilizable con sus casos de prueba. El portal usa el captcha de imagen de la plataforma, de un solo uso y con límite de intentos, sin servicios externos. Donde el pliego del cliente cita normas ecuatorianas se conserva su texto y se propone la adaptación chilena (firma electrónica avanzada según la Ley 19.799, verificación en un visor estándar, retenciones de archivo configurables), marcada como pendiente de confirmar. Quedan nueve dudas abiertas para el usuario. La especificación y las seis decisiones de arquitectura quedaron aprobadas; la implementación no ha comenzado.

Entrada técnica: `docs/history/2026-12-04_sistema-gestion-documental-localizacion-chile-aprobaciones--architect.md`. Amplía `docs/change_logs/20261204-sistema-gestion-documental-dudas-resueltas.md`.

## Contenido del cambio

- Hora y fechas chilenas, con horario de verano.
- Validación de RUT y pasaporte reutilizable.
- Captcha de imagen único y con límite de intentos en el portal.
- Especificación y decisiones de arquitectura aprobadas.

## Notas

Sin cambios de código. Nueve dudas nuevas pendientes del usuario, sobre todo firma electrónica en Chile y normativa de archivos.
