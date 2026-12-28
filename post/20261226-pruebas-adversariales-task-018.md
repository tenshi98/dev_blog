---
title: "Pruebas adversariales del asistente de correos, cuarta entrega"
tags:
  - testing
  - seguridad
---

# Pruebas adversariales del asistente de correos, cuarta entrega

## Descripción

### Contexto

El motor que lee los correos, decide qué hacer y envía las respuestas necesitaba pruebas con entradas hostiles.

### Porqué

Encontrar los fallos antes que un tercero (proyecto de pruebas adversariales, TASK-018).

### Detalle

De 1028 casos, 24 fallan, todos por defectos de gravedad baja. Los enlaces firmados y el cifrado de credenciales superaron todas las pruebas.

## Contenido del cambio

Algunas respuestas mal formadas provocan errores internos, la vista previa de un correo puede darse por guardada sin estarlo y el nombre de un destinatario puede alterar la cabecera del mensaje.

No se ha modificado el código de la aplicación.
