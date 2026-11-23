---
title: "Base técnica para los informes predictivos"
tags:
  - informes
  - predicciones
  - php-ml
---

# Base técnica para los informes predictivos

## Descripción

Se aprobó la decisión de arquitectura de los futuros informes predictivos (reposición de bodegas, riesgo de cancelación de reservas, segmentación de clientes y uso anómalo de tokens) y se construyó la pieza común que usarán los cuatro: un helper de aprendizaje automático que carga la librería, limita las muestras, controla tiempo y memoria y calcula métricas y modelos.

También se fijaron criterios de datos: en el riesgo de cancelación, canal, origen y comuna se miden por su tasa histórica de cancelación calculada solo con datos de entrenamiento, para no filtrar información del futuro al modelo; las cotizaciones solo influyen en la recencia de cada cliente.

El helper trae su propia batería de pruebas (72 comprobaciones). Los informes aún no están visibles: quedan las confirmaciones de datos en la base de desarrollo y la implementación de cada módulo.
