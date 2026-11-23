---
title: "Informe de reposición predictiva en bodegas"
tags:
  - bodegas
  - php-ml
  - informes
---

# Informe de reposición predictiva en bodegas

## Resumen

Nuevo informe "Reposición Predictiva" en `bodegas`: predice la demanda semanal por producto con regresión lineal y avisa de los productos cuyo stock no la cubre. El botón Recalcular (nivel Editar) entrena y guarda el resultado.

## Descripción

### Contexto
Primer informe del proyecto `informes-predictivos-phpml`, sobre el helper `FunctionsMachineLearning` ya existente.

### Porqué
Anticipar la reposición comparando la demanda semanal predicha con el stock actual y el stock límite de cada producto.

### Descripción
El installer de bodegas registra el permiso, 3 rutas, 2 tablas `bodegas_pred_*` con sus índices y el mapeo de columnas. El controlador `informeReposicion` agrega la demanda en SQL (egresos sin traspasos), calcula la tendencia por producto, clasifica la alerta (OK, bajo límite, bajo demanda predicha) y sugiere la cantidad a reponer. Las vistas muestran filtro, panel de la última ejecución (MAE/RMSE frente a la media) y tabla exportable a Excel.

## Contenido del cambio

Solo se lee el último resultado guardado; el entrenamiento ocurre únicamente al pulsar Recalcular (POST, CSRF, una ejecución activa por informe, intervalo mínimo de 60 s, retención de 3 ejecuciones).

## Notas

Requiere "Actualizar Módulo" en bodegas. El criterio de demanda (egreso real sin traspasos) está aprobado pero pendiente de verificar con datos reales. Sin breaking changes.
