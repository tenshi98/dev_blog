---
title: "Ajustes a las pruebas de firma electrónica tras la revisión"
tags:
  - testing
---

# Ajustes a las pruebas de firma electrónica tras la revisión

## Descripción

### Contexto

La revisión encontró una prueba que ejecutaba la tarea programada real y otras que no podían fallar.

### Porqué

Que las pruebas no toquen datos ni envíen correos reales y que cada una compruebe su control.

### Detalle

No se envió ningún correo: no había enlaces de firma. Se corrigió además una numeración repetida de defectos.

## Contenido del cambio

Solo se han ajustado las pruebas y su documentación. No se ha modificado el código de la aplicación.
