---
title: "Alcance de pruebas acotado también para el revisor"
tags:
  - proceso
  - pruebas
---

# Alcance de pruebas acotado también para el revisor

## Resumen

El revisor ejecuta solo las pruebas del módulo que revisa y de los que toca; las pruebas completas quedan para la revisión general de cierre.

## Descripción

### Contexto

La regla de alcance acotado solo cubría al tester, y el revisor seguía ejecutando todas las pruebas en cada revisión.

### Porqué

Repetir todas las pruebas en cada revisión cuesta mucho tiempo y consumo sin aportar más que la revisión general del final.

### Descripción

Se añade la regla a las instrucciones del revisor y se nombra al revisor en las reglas generales y en la receta de cierre.

## Contenido del cambio

El revisor ejecuta solo la suite del módulo revisado y de los módulos afectados. Excepción: petición expresa o cambio en código compartido. La revisión ya en curso no se modifica.

## Notas

Sin breaking changes. Aplica a este proyecto y a los futuros, desde las revisiones que se lancen a partir de ahora.
