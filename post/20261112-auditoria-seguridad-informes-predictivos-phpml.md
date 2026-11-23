---
title: "Auditoría de seguridad de los informes predictivos con php-ml"
tags:
  - seguridad
  - php-ml
  - auditoria
---

# Auditoría de seguridad de los informes predictivos con php-ml

## Resumen

Se auditó la implementación de los cuatro informes predictivos y del helper de aprendizaje automático. Sin hallazgos críticos; el principal es que los avisos Deprecated de php-ml en PHP 8.3 abortan dos de los recálculos.

## Descripción

### Contexto

Los informes de reposición, riesgo de cancelación, segmentación de clientes y uso anómalo de tokens guardan resultados en tablas `*_pred_*` mediante un POST protegido.

### Porqué

Cerrar TASK-011.2 con evidencia sobre CSRF, permisos, SQL, XSS, datos personales, límites de recursos y exposición MCP.

### Descripción

Revisión de solo lectura del código y una prueba CLI de php-ml; informe en `projects/informes-predictivos-phpml/validation/security-audit.md`.

## Contenido del cambio

Los controles de CSRF, método, nivel, SQL parametrizado, escape en vistas, ausencia de `unserialize` y protección de `Argumentos`/`Token` son conformes. Se detectaron riesgos de disponibilidad (avisos Deprecated, topes de recursos) y truncados silenciosos en la detección de tokens.

## Notas

Sin breaking changes ni acción requerida; correcciones propuestas en el informe.
