---
title: "Plantillas de documentos del portal ciudadano"
tags:
  - sistema-gestion-documental
  - ciudadanos
  - plantillas
---

# Plantillas de documentos del portal ciudadano

## Resumen
La institución ya puede crear y editar las plantillas de documentos que se usan al aceptar solicitudes del portal.

## Descripción

### Contexto
Cuando se acepta una solicitud, se genera un documento a partir de la plantilla del formulario.

### Porqué
Cada trámite necesita su propio texto base, con espacios para los datos del ciudadano.

### Descripción
Nueva pantalla de plantillas con listado, búsqueda, creación, edición y borrado. El cuerpo se escribe en un editor y admite variables con la forma {{clave}}, que se llenan con los campos del formulario. El texto se limpia al guardar. Una plantilla que usa algún formulario no se puede borrar: se inactiva. Incluye pruebas automáticas (524 casos, sin fallos).

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-081-ciudadanos-plantillas--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
