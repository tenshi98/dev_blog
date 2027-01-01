---
title: "Recursos Humanos: contratos que entran en vigencia en su fecha"
tags:
  - recursos-humanos
  - contratos
---

# Recursos Humanos: contratos que entran en vigencia en su fecha

## Resumen

Un contrato o anexo con inicio futuro ahora se aprueba antes y se aplica en su fecha. Se corrigen además los hallazgos de la revisión de contratos.

## Descripción

### Contexto

Los contratos solo se podían activar desde su fecha de inicio, y la revisión encontró un choque de identificadores de adjuntos y seis advertencias.

### Porqué

Los contratos y anexos se firman antes de empezar a regir.

### Descripción

Estado «Aprobado», función para que el cron aplique lo vencido, prórroga como anexo, anulación de firmas a medias con nivel 4, y adjuntos con identificadores propios.

## Contenido del cambio

Al aprobar un contrato futuro no cambia nada todavía. Llegada la fecha, termina lo anterior la víspera y se actualiza la ficha.

## Notas

El cron que lo aplica solo todavía no existe: mientras tanto se usa «Aplicar ahora». La acción «Anular firma a medias» aparece al instalar o actualizar el módulo.
