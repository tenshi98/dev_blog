---
title: "Asistente de correos: la re-revisión de la puerta S2 detecta evasiones pendientes en el validador de SQL"
tags:
  - asistente-correos
  - seguridad
  - revision
---

# Asistente de correos: la re-revisión de la puerta S2 detecta evasiones pendientes en el validador de SQL

## Resumen

Se confirman las correcciones de enlaces firmados, invalidación de la prueba SMTP e ids cifrados, pero el validador de SQL de la BD externa aún admite 5 formas de leer tablas no permitidas.

## Descripción

### Contexto

El developer cerró los hallazgos de seguridad de la puerta S2 y se repitió la revisión de forma independiente.

### Qué se hizo

Se probaron 47 consultas de evasión, se verificó el código y se ejecutaron las suites (2130 casos, 0 fallos).

### Resultado

Quedan evasiones con coma tras `ON`/`USING`, `STRAIGHT_JOIN` y `TABLE`. La puerta S2 sigue abierta hasta corregirlas.
