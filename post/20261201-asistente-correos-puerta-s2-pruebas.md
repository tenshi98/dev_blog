---
title: "Asistente Correos: pruebas de la puerta S2"
tags:
  - asistente-correos
  - testing
---

# Asistente Correos: pruebas de la puerta S2

## Resumen

16 suites del módulo ejecutadas por CLI: 3223 casos, 7 FALLO que corresponden a defectos reales ya revisados (R-S2-1, R-S2-2, R-S2-3). TASK-032.5 queda bloqueada.

## Descripción

### Contexto

Las suites de Automatizaciones, Operación, Casillas, Credenciales, BD externa y el motor S1 estaban en verde, pero sin casos para los hallazgos de la revisión 032.4.

### Porqué

La puerta exige comprobar que las pruebas detectan regresiones y cubren V-18, V-19, V-21 y V-26.

### Descripción

Se ejecutaron 20 mutaciones puntuales (restauradas), se cerraron 3 huecos con casos nuevos y se añadieron 7 casos que fallan a propósito mientras los defectos sigan abiertos.

## Contenido del cambio

Casos nuevos en 4 suites de `admin/app/modules/asistenteCorreos/testing/`. Evidencia y defectos en `projects/asistente-correos/validation/validation.md` y en `docs/history/2026-12-01_asistente-correos-puerta-s2-pruebas--tester.md`. No verificado: flujo manual en navegador y borrado del último destinatario `duda` (TASK-011 no existe).
