---
title: Gestión documental: RUT con la validación que ya existe y dudas resueltas
tags:
  - Gestión documental
  - Especificación
  - SDD
  - Chile
---

# Gestión documental: RUT con la validación que ya existe y dudas resueltas

## Resumen

El sistema de gestión documental reutilizará la validación de RUT que la plataforma ya tiene, en lugar de crear una nueva, y se resolvieron las nueve dudas que quedaban sobre la adaptación a Chile. Todavía no se programa nada.

## Descripción

### Contexto

La especificación proponía una función nueva para validar el RUT, con un rango de números permitido, y dejaba nueve preguntas abiertas.

### Porqué

El usuario indicó que la plataforma ya validaba y pedía el RUT, y prefirió reutilizarlo sin cambiar nada. También respondió las preguntas pendientes.

### Descripción

El RUT se valida con lo existente (dígito verificador, con o sin puntos y con guion obligatorio) y no se limita a un rango. Cada módulo deja el RUT guardado en un formato uniforme; este detalle queda por confirmar. Se aceptaron la lectura chilena de la firma electrónica (Ley 19.799, certificadora acreditada, verificación en Adobe Acrobat), el cuadro de clasificación y las retenciones configurables y vacíos que entrega el cliente, la hora local actual, el formato de fecha día-mes-año con hora, y solo RUT o pasaporte. El captcha de imagen sin audio se acepta como limitación conocida: la institución puede crear la cuenta de quien no pueda resolverlo. El nombre del cliente pasa a ser «la institución» y se configura al instalar.

Entrada técnica: `docs/history/2026-12-04_sistema-gestion-documental-rut-existente-dudas-nuevas-resueltas--architect.md`. Amplía `docs/change_logs/20261204-sistema-gestion-documental-localizacion-chile-aprobaciones.md`.

## Contenido del cambio

- Se quitó la función nueva de RUT y sus 10 tareas; se usa la validación existente.
- Nueve dudas resueltas y aprobadas por el usuario.
- Nombre del cliente configurable en lugar de fijo.

## Notas

Sin cambios de código. Queda por confirmar el formato uniforme de guardado del RUT.
