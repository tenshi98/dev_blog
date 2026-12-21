---
title: Corregido el XSS almacenado en el historial de eventos de reservas
tags:
  - Seguridad
  - Reservas
---

# Corregido el XSS almacenado en el historial de eventos de reservas

## Descripción

El historial de cambios de una reserva de espacios mostraba sin neutralizar el nombre de los recursos y el centro de costo, de modo que un usuario con permisos bajos podía guardar contenido activo que se ejecutaba al abrir la reserva. Ahora las dos vistas del historial escapan cada texto y solo conservan el salto de línea propio del sistema, lo que protege también los registros ya guardados; además el controlador escapa esos valores al construir el evento. Se actualizó la suite de pruebas del módulo con casos que reproducen los payloads del hallazgo. Quedan pendientes limpiar los registros históricos, añadir una política CSP y auditar otras vistas; el detalle técnico está en `docs/history/2026-12-10_fix-xss-evento-reservas-espacios--developer.md`.
