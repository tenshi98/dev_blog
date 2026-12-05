---
title: "Asistente de correos: las 5 evasiones del validador de SQL se corrigen, pero aparece otra por comillas"
tags:
  - asistente-correos
  - seguridad
  - revision
---

# Asistente de correos: las 5 evasiones del validador de SQL se corrigen, pero aparece otra por comillas

## Resumen

El validador de SQL de la BD externa ya rechaza las evasiones con coma tras `ON`/`USING`, `STRAIGHT_JOIN` y `TABLE`, pero se puede saltar mezclando comillas dobles o la barra invertida con comillas simples.

## Descripción

### Contexto

El developer corrigió los últimos fallos señalados y se repitió la revisión de forma independiente.

### Qué se hizo

Se repitieron las 66 pruebas anteriores, se añadieron 47 nuevas y se ejecutaron las 7 suites (2169 casos, 0 fallos).

### Resultado

Quedan 2 evasiones por desincronización de comillas. La puerta S2 sigue abierta hasta corregirlas.
