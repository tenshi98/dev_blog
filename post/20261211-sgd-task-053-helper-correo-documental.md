---
title: "Avisos por correo del módulo documental"
tags:
  - sistema-gestion-documental
  - correo
---

# Avisos por correo del módulo documental

## Resumen
El módulo documental ya tiene su helper para avisar por correo.

## Descripción
`FunctionsDocumentalCorreo` prepara y envía los avisos de documento recibido, documento informado, firma pendiente y firma externa con las plantillas del sistema. Respeta el interruptor general del módulo y el de cada caso, no incluye el contenido de los documentos confidenciales y, si un envío falla, lo registra sin datos sensibles y sin bloquear la acción. Detalle técnico en `docs/history/2026-12-11_sgd-task-053-helper-correo-documental--developer.md`.
