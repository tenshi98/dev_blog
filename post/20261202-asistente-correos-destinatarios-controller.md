---
title: "Asistente de correos: ya se pueden gestionar los destinatarios de una automatización"
tags:
  - asistente-correos
  - destinatarios
  - seguridad
---

# Asistente de correos: ya se pueden gestionar los destinatarios de una automatización

## Resumen

La pestaña Destinatarios tiene su lógica: alta, edición y borrado de quién decide dudas, recibe avisos o el resumen diario.

## Descripción

### Contexto

Cada automatización necesita saber a quién enviar las dudas, los avisos por hora y el resumen diario. Hasta ahora no había forma de gestionarlos.

### Porqué

Sin decisores una automatización activa no puede resolver sus dudas.

### Descripción

Se creó el controlador de Destinatarios. Un mismo correo puede tener varios roles, pero no repetir el mismo rol. Una automatización activa nunca se queda sin un destinatario activo que decida dudas: no se puede borrarlo, desactivarlo ni cambiarle el rol si es el último. Todos los identificadores viajan cifrados y se comprueba que el destinatario pertenece a la automatización indicada.

## Contenido del cambio

Solo la lógica del servidor; las pantallas llegan en la siguiente entrega.

## Notas

Sin breaking changes.
