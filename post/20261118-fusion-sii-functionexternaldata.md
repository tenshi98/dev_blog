---
title: "Indicadores del SII movidos a la clase functionExternalData"
tags:
  - "refactor"
  - "sii"
---

# Resumen

Los dos métodos de indicadores del SII se fusionaron en `functionExternalData::getDataSIIindicadores()`, que ya no recibe la URL.

## Descripción

### Contexto

`FunctionsServerWeb` tenía `getDataSIIindicadores($URL)` y `getDataSIIindicador($URL, $Indicador)`.

### Porqué

Agrupar los datos de fuentes externas en una clase propia y simplificar la llamada: la URL del RSS (`https://zeus.sii.cl/admin/rss/sii_ind_rss.xml`) queda interna.

### Detalle

- Nueva clase `functionExternalData` con `getDataSIIindicadores(string $Indicador = '')`: sin argumento lista todos; con texto devuelve el indicador coincidente.
- `UIWidgetsIndicators` actualizado; métodos antiguos eliminados de `FunctionsServerWeb`.
- Más robusto ante fallos del RSS (ya no itera si la descarga falló).

Detalle técnico: `docs/history/2026-11-18_fusion-sii-functionexternaldata--developer.md`.
