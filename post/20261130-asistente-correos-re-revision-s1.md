---
title: "Asistente Correos: segunda revisión de la primera entrega"
tags:
  - Asistente Correos
  - Revisión
  - Seguridad
---

# Asistente Correos: segunda revisión de la primera entrega

## Resumen

Se volvieron a revisar las correcciones hechas tras la primera revisión. Casi todas quedaron bien, pero se encontró un hueco en el validador de plantillas, así que la entrega aún no se da por cerrada.

## Descripción

### Contexto

Tras corregir los avisos de la primera revisión, había que confirmarlo con una persona independiente antes de cerrar la entrega.

### Porqué

Un estilo escrito con caracteres de escape en una plantilla puede saltarse el filtro y hacer que el correo cargue contenido externo, lo que permite rastrear a quien lo abre.

### Descripción

Las direcciones de red peligrosas, la exigencia de HTTPS, las dependencias y la protección de la carpeta de instalación están correctas, y las 1343 pruebas pasan. El validador de plantillas ya rechaza todos los trucos de la primera revisión, pero acepta estilos con escapes. Queda un aviso por corregir.

## Contenido del cambio

- Un aviso nuevo registrado en la validación del proyecto.
- Pendientes de las siguientes entregas anotados con su destino.
- No se modificó código del producto.

Detalle técnico: `docs/history/2026-11-30_asistente-correos-re-revision-s1--reviewer.md`.
