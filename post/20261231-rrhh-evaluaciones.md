---
title: "Evaluación anual en Recursos Humanos"
tags:
  - recursos-humanos
  - evaluaciones
---

# Evaluación anual en Recursos Humanos

## Resumen

Recursos Humanos permite definir plantillas de evaluación, abrirlas por trabajador o en bloque, recibir la autoevaluación desde el portal y cerrar la nota.

## Descripción

### Contexto

El módulo ya tenía las tablas de evaluaciones, pero ninguna pantalla.

### Porqué

Hacía falta llevar la evaluación anual dentro de la plataforma, con criterios ponderados y una nota calculada por el servidor.

### Descripción

Se añadieron el controlador y las vistas de evaluaciones, los catálogos de plantillas y criterios, la pestaña en la ficha del trabajador y las pantallas del portal. Las suites de pruebas están escritas y aún sin ejecutar.

## Contenido del cambio

La persona designada evalúa cada criterio, el sistema calcula la nota ponderada y el trabajador la ve cuando está evaluada.

## Notas

Acción requerida en instalaciones existentes: volver a ejecutar los permisos de evaluaciones de `portal_trabajadores_usuario.sql`.
