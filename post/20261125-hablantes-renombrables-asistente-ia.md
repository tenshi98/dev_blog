---
title: "Más de dos hablantes y renombrarlos en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Más de dos hablantes y renombrarlos en el Asistente IA

## Resumen

Las conversaciones del Asistente IA admiten hasta seis hablantes (A a F) y cada uno se puede renombrar desde la pantalla de sesión. Es una entrega parcial: los nombres todavía no aparecen en el detalle ni en la exportación.

## Descripción

### Contexto

La separación de voces estaba limitada a dos personas y las etiquetas eran siempre «Hablante A» o «Hablante B».

### Porqué

Reuniones con más participantes necesitan distinguir quién habla y poder poner nombre a cada voz.

### Detalle

- Nueva tabla de hablantes por conversación y nuevo endpoint para guardar el nombre; solo el dueño de la conversación puede renombrar.
- La diarización admite entre 2 y 6 hablantes y mantiene el mismo código durante la sesión; Conversaciones usa hasta 6.
- En la sesión aparece un chip por hablante detectado: al pulsarlo se edita el nombre, se guarda y se actualiza en los turnos ya mostrados.
- Al borrar una conversación se borran también sus nombres de hablantes.
- Pendiente: mostrar los nombres en el detalle y en la exportación, recuperarlos al reabrir la sesión y probarlo en navegador. Requiere «Actualizar Modulo» para crear la tabla y la ruta.
