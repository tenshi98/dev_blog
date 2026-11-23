---
title: "Correcciones del helper ML y documentación de informes predictivos"
tags:
  - php-ml
  - informes-predictivos
  - fix
---

# Correcciones del helper ML y documentación de informes predictivos

## Resumen

`FunctionsMachineLearning` ya no aborta por avisos Deprecated de php-ml en PHP 8.3, el presupuesto vigila también la memoria y se retira la falsa reproducibilidad; docs y specs alineadas.

## Descripción

### Contexto
Hallazgos H-1, M-1, A-8, S-7, A-12 y TASK-011.4 de `projects/informes-predictivos-phpml/validation/`.

### Porqué
Los avisos de php-ml pasaban por el manejador de F3 y devolvían 500.

### Qué cambió
`runPhpMl`, precarga en `loadPhpMl`, `trainForest`, `checkBudget` con memoria, sin `mt_srand`; prueba `sinAvisosDeprecatedTest`; excepción ADR-0020 en `methods.md` y `checklist.md`; specs corregidas.

### Impacto
Los controladores deben usar `runPhpMl`/`trainForest`. Límite residual: php-ml no es interrumpible.

### Cómo validar
`php -l` y script CLI con manejador estricto bajo E_ALL (OK). Detalle: `docs/history/20261112-correcciones-helper-docs.md`.
