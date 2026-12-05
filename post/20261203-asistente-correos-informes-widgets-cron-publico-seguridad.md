---
title: "Asistente de correos: informes, widgets, cron, páginas públicas y seguridad de sesión"
tags:
  - asistente-correos
  - informes
  - seguridad
---

# Asistente de correos: informes, widgets, cron, páginas públicas y seguridad de sesión

## Resumen

Se completan los cinco informes del asistente, sus cuatro widgets, los cron jobs, las páginas públicas de respuesta y la política de seguridad de sesión y login.

## Descripción

### Contexto

El módulo tenía listo el núcleo, las pestañas de la ficha y las plantillas, pero faltaban la parte de consulta, la operación programada y la cara pública.

### Porqué

Permitir seguir lo que hace el asistente (avisos, envíos, costos de IA, log MCP, corridas), automatizar su mantenimiento y que los destinatarios respondan sin sesión.

### Descripción

- **Informes:** avisos, enviados, costos de IA, log del MCP y corridas, con filtros validados y exportación a Excel.
- **Widgets:** actividad, costos de IA, infraestructura y detalle por automatización, con la acción de reabrir dudas para quien tiene nivel suficiente.
- **Cron:** revisión de cruces, notificaciones, resumen diario y mantenimiento con alertas de salud y retenciones.
- **Páginas públicas:** responder una duda, valorar un aviso y conectar Gmail o Microsoft, con enlace de un solo uso y protección CSRF.
- **Seguridad de plataforma:** tiempo de inactividad, bloqueo por intentos fallidos y reglas de contraseña pasan a ser configurables desde las opciones del sistema.

Cada pieza tiene su suite, todas en verde por CLI. Detalle técnico: `docs/history/2026-12-03_asistente-correos-tasks-020-028--developer.md`.
