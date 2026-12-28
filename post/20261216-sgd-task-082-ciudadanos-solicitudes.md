---
title: "Revisión de solicitudes del portal ciudadano"
tags:
  - sistema-gestion-documental
  - ciudadanos
  - solicitudes
---

# Revisión de solicitudes del portal ciudadano

## Resumen
El personal ya puede revisar las solicitudes que llegan del portal, aceptarlas (se crea el documento) o rechazarlas con un motivo.

## Descripción

### Contexto
Los ciudadanos envían solicitudes y archivos desde el portal, protegidos para que solo el sistema interno pueda leerlos.

### Porqué
Cada solicitud debe ser revisada por una persona antes de entrar al sistema documental.

### Descripción
Nueva pantalla con el listado de solicitudes (filtro por radicado, estado y formulario) y un resumen con los datos enviados y los archivos, que se pueden descargar. Al aceptar, se crea el documento con su número, su cuerpo y sus adjuntos, y llega a los jefes del área de destino, quedando el recorrido y la auditoría. Al rechazar, se indica el motivo. Los PDF firmados se pueden verificar. Incluye pruebas automáticas (258 casos, sin fallos). El aviso por correo al ciudadano queda pendiente de registrar sus plantillas.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-082-ciudadanos-solicitudes--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
