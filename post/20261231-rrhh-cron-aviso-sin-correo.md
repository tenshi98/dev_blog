---
title: "Recursos Humanos: aviso por trabajador sin correo"
tags:
  - recursos-humanos
  - asistencia
---

# Recursos Humanos: aviso por trabajador sin correo

## Descripción

### Contexto

Un trabajador sin correo válido se quedaba sin comprobante de marca y nadie se enteraba.

### Porqué

Recursos Humanos necesita saberlo para completar el correo.

### Detalle

- El cron de asistencia notifica en el sistema a quienes ven Trabajadores, una sola vez por trabajador.
- El comprobante no se reintenta.
- Las pruebas están escritas y aún no se han ejecutado.
