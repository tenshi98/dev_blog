---
title: "Campañas de notificaciones: tablas, permisos y plantillas"
tags:
  - campanas
  - whatsapp
---

# Campañas de notificaciones: tablas, permisos y plantillas

## Resumen

Tres tablas, dos permisos (posiciones 11 y 12; Segmentación pasa a la 13), rutas y 14 plantillas precargadas.

## Descripción

### Contexto

El módulo solo permitía mensajes ligados a las partidas de una campaña de venta.

### Porqué

El usuario pidió enviar saludos y avisos a grupos de clientes y registrar a quién se le envió.

### Descripción

Tres tablas, dos permisos (posiciones 11 y 12; Segmentación pasa a la 13), rutas y 14 plantillas precargadas.

## Contenido del cambio

Los permisos se asocian a sus rutas por posición: el permiso opcional de Segmentación debe seguir siendo el último.

## Notas

Requiere instalar `20261225_01_campanas_notificaciones.sql`, ejecutar «Actualizar Modulo» y asignar los permisos.
