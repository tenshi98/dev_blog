---
title: "Nuevo informe predictivo: riesgo de cancelación de reservas"
tags:
  - reservas_servicios
  - php-ml
  - informe
---

# Nuevo informe predictivo: riesgo de cancelación de reservas

## Resumen

Reservas de servicios incorpora el informe "Riesgo de Cancelación": calcula con php-ml la probabilidad de cancelación de cada reserva abierta y la clasifica en riesgo bajo, medio o alto. Un botón Recalcular (nivel Editar) actualiza la predicción.

## Descripción

### Contexto

El módulo no tenía ningún informe predictivo. El helper de aprendizaje automático ya estaba disponible (proyecto informes-predictivos-phpml).

### Porqué

Permitir priorizar la gestión de reservas con más probabilidad de cancelarse.

### Descripción

Se amplió el instalador del módulo (permiso, rutas, dos tablas de resultados y sus índices), se creó el controlador `informeRiesgoCancelacion` con sus vistas y una suite de pruebas. El modelo es un RandomForest con línea base NaiveBayes; las tasas históricas de cancelación por canal, origen y comuna se calculan en SQL solo con reservas de entrenamiento para evitar fuga de datos.

## Contenido del cambio

El informe muestra la última ejecución (fecha, muestras, duración y métricas), una tabla filtrable por estado, canal y nivel de riesgo, y exportación a Excel. Recalcular solo está disponible con nivel 2 y registra cada ejecución.

## Notas

Requiere "Actualizar Modulo" para crear las tablas y el permiso. Los estados 13 (completada) y 14 (cancelada) son un supuesto aprobado aún no verificado en la base de datos. Sin breaking changes.
