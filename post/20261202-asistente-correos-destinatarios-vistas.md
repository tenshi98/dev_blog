---
title: "Asistente de correos: ya se pueden gestionar los destinatarios desde la ficha"
tags:
  - asistente-correos
  - frontend
  - destinatarios
---

# Asistente de correos: ya se pueden gestionar los destinatarios desde la ficha

## Resumen

La pestaña Destinatarios de una automatización muestra la lista y permite ver, crear, editar y borrar destinatarios en modales.

## Descripción

### Contexto

El backend de Destinatarios ya existía, pero faltaban las pantallas.

### Porqué

Permitir decidir quién recibe las dudas, los avisos por hora y el resumen diario sin tocar la base de datos.

### Descripción

Se añaden cuatro vistas (lista, detalle, alta y edición). Ningún identificador viaja en claro, la vista de detalle es solo de lectura y toda salida va escapada.

## Contenido del cambio

Un mismo correo puede tener varios roles (decide dudas, avisos, resumen), pero solo una vez cada uno.

## Notas

Una automatización activa debe conservar al menos un destinatario activo que decida dudas; el sistema lo rechaza si se intenta quitar al último. Pendiente revisión visual en navegador.
