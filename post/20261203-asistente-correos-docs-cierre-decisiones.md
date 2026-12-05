---
title: "Asistente de correos: documentación al día tras el cierre"
tags:
  - asistente-correos
  - documentacion
---

# Asistente de correos: documentación al día tras el cierre

## Resumen

Las especificaciones del asistente de correos recogen ahora las decisiones tomadas al cerrar el proyecto y los riesgos aceptados.

## Descripción

### Contexto

Al cerrar el proyecto quedaron decisiones ya funcionando en el código pero sin escribir, y algunas correcciones de la documentación a medias.

### Porqué

Que quien mantenga el módulo encuentre en un solo sitio cómo se comporta cada pantalla y qué riesgos se aceptaron a propósito.

### Descripción

Se documentan las reglas de las casillas de correo, del panel, de las páginas públicas (avisos, dudas y conexión OAuth), el filtro de la lista de automatizaciones y los helpers de la ficha. Se corrigen las tablas de rutas de reglas y plantillas con sus respuestas reales (404, 400, versiones) y la retención de versiones (50, no 20). El riesgo de DNS rebinding en las pruebas de conexión queda anotado como aceptado, con sus límites.

Detalle técnico: `docs/history/2026-12-03_asistente-correos-docs-cierre-decisiones--documentation.md`.
