---
title: "Solicitud y descarga de respaldos por periodo"
tags:
  - sistema-gestion-documental
  - documental
  - respaldos
---

# Solicitud y descarga de respaldos por periodo

## Resumen
Quien tenga el permiso «Documental - Respaldos» ya puede pedir el respaldo de un periodo y descargarlo en un ZIP cuando esté listo.

## Descripción

### Contexto
El sistema ya generaba respaldos con un proceso programado, pero los usuarios no tenían una pantalla para pedirlos ni para bajarlos.

### Porqué
Cualquier usuario con el permiso debe poder respaldar un periodo concreto sin depender de su cargo ni de soporte técnico.

### Descripción
La pantalla Respaldos lista las solicitudes del propio usuario (periodo, estado, tamaño y vencimiento) con filtro por estado. «Solicitar Respaldo» pide un periodo de hasta 366 días y permite una sola solicitud pendiente a la vez. Cuando el proceso la deja lista aparece el botón de descarga; la descarga se registra en la auditoría y solo la puede hacer quien la pidió. Las solicitudes vencidas o fallidas se pueden borrar.

## Contenido del cambio
Controlador `documentalRespaldos`, 6 vistas y la suite `documentalRespaldosTesting` (244 casos, 0 fallos, por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-072-documental-respaldos--developer.md`. No verificado en navegador.
