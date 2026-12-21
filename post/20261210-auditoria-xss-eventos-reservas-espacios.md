---
title: Auditoria de seguridad del historial de eventos de reservas
tags:
  - Seguridad
  - Reservas
---

# Auditoria de seguridad del historial de eventos de reservas

## Descripción

Se reviso, sin modificar codigo, como el modulo de reservas de espacios muestra el historial de cambios de una reserva. Se confirmo que ciertos textos escritos por usuarios (el centro de costo y el nombre de un recurso) se guardan en el historial sin neutralizar y se muestran tal cual, lo que permitiria a un usuario con permisos bajos insertar contenido activo que ejecute otro usuario al abrir la reserva. La correccion recomendada queda pendiente para el equipo de desarrollo; el detalle tecnico esta en la entrada de `docs/history/` del mismo dia.
