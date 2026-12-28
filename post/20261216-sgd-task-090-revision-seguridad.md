---
title: "Revisión de seguridad del sistema de gestión documental"
tags:
  - sistema-gestion-documental
  - seguridad
---

# Revisión de seguridad del sistema de gestión documental

## Resumen
Se revisó la seguridad del sistema completo y no se encontraron problemas graves; quedan dos mejoras recomendadas para decidir.

## Descripción

### Contexto
Antes de entregar el sistema se necesitaba una revisión transversal de cómo protege los archivos, los permisos, la firma, el portal y el registro de actividad.

### Porqué
Los documentos son sensibles y la firma y el portal están expuestos a personas ajenas a la institución.

### Descripción
Los archivos están bien cifrados, el acceso a cada documento se comprueba siempre, el enlace de firma externa sirve una sola vez y el portal está aislado del resto. Se recomienda decidir si la búsqueda global debe ocultar los documentos confidenciales de otros y ampliar el registro de actividad a los cambios de áreas, listas y cuentas del portal. No se cambió nada del sistema.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-090-revision-seguridad--developer.md` y el informe en `projects/sistema-gestion-documental/validation/validation.md`.
