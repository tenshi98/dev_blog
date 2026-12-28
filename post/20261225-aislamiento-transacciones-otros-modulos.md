---
title: "Revisión: operaciones simultáneas en otros módulos"
tags:
  - revision
---

# Revisión: operaciones simultáneas en otros módulos

## Resumen

Se revisaron otros módulos tras un fallo encontrado en el CRM. Hay riesgos confirmados; todavía no se ha cambiado nada.

## Descripción

### Contexto

La base de datos puede rechazar operaciones simultáneas o mostrarles información anterior.

### Porqué

Para decidir la corrección antes de que afecte a usuarios.

### Descripción

- Reservas de servicios: con asignación automática, dos personas podrían reservar al mismo trabajador en el mismo horario.
- Documentos: varias emisiones simultáneas pueden fallar y obligar a repetir.
- Hay otros puntos en bodegas, facturación y campañas que falta probar.

## Contenido del cambio

Solo la revisión.

## Notas

La corrección está pendiente de decisión.
