---
title: "Pruebas del asistente de correos, ajustes tras la revisión"
tags:
  - testing
  - seguridad
---

# Pruebas del asistente de correos, ajustes tras la revisión

## Descripción

### Contexto

La revisión de la tercera entrega señaló pruebas que podían aprobar sin comprobar de verdad la protección.

### Porqué

Una prueba solo sirve si puede fallar.

### Detalle

Se endurecieron las pruebas y se añadieron los rechazos de la exportación a Excel. De 2478 casos, 22 fallan.

## Contenido del cambio

Apareció un hallazgo menor más: la protección de direcciones de red no limita el largo del nombre del servidor. No se ha modificado el código de la aplicación.
