---
title: "Segmentación RFM de clientes con KMeans en el módulo de campañas"
tags:
  - campanas
  - informes
  - php-ml
  - segmentacion
---

# Segmentación RFM de clientes con KMeans en el módulo de campañas

## Resumen

Nuevo informe `informeSegmentacionClientes` en campañas: agrupa a los clientes por recencia, frecuencia y monto con KMeans. El cálculo solo corre al pulsar "Recalcular"; el informe lee el último resultado guardado.

## Descripción

### Contexto

El proyecto de informes predictivos ya tenía el helper `FunctionsMachineLearning`. El módulo de campañas no tenía permiso, rutas ni tablas para este informe.

### Porqué

Dar a los usuarios con nivel de edición una segmentación de clientes (Campeones, Leales, En riesgo, Dormidos, Otros) sin penalizar el rendimiento: SQL agrega los datos y php-ml solo recibe una fila por cliente.

### Descripción

- El instalador de campañas crea tres tablas `campanas_pred_*`, sus índices, el permiso y las rutas `listAll`, `search` y `recalcular`.
- `Recalcular` valida método, nivel y parámetros (meses 6-36, segmentos 2-8), abre una ejecución, calcula y guarda en una transacción, y conserva las 3 últimas ejecuciones.
- Las cotizaciones solo afectan a la recencia y se muestran como columna informativa; con más de 10.000 clientes se toman los de mayor monto.

## Contenido del cambio

Pantalla con filtro por segmento, panel de la última ejecución, resumen por segmento, tabla de clientes y exportación a Excel. El botón Recalcular solo aparece con nivel 2 o superior.

## Notas

Hay que ejecutar "Actualizar Módulo" de campañas para crear tablas, permiso y rutas (requiere los módulos de cotizaciones y reservas de servicios instalados). Sin breaking changes.
