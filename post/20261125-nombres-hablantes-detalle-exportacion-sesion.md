---
title: "Los nombres de los hablantes ya se ven en el detalle, la exportación y al reabrir la sesión"
tags:
  - asistenteIA
  - asistente_ia_v2
  - hablantes
---

# Los nombres de los hablantes ya se ven en el detalle, la exportación y al reabrir la sesión

## Resumen

Los nombres que se ponen a los hablantes de una conversación aparecen ahora en el detalle, en las exportaciones txt, srt y vtt, y al volver a abrir la sesión.

## Descripción

### Contexto

Se podía renombrar a cada hablante, pero el nombre solo se veía en el momento: el detalle y las exportaciones seguían mostrando «Hablante A», «Hablante B», y los chips de una sesión reabierta volvían sin nombre.

### Cambio

El detalle de la conversación y la exportación leen los nombres guardados; un hablante sin nombre sigue apareciendo como «Hablante X». La pantalla de sesión recibe los nombres y recrea los chips con ellos. Solo se leen los nombres de conversaciones a las que el usuario tiene acceso, y un fallo al leerlos no impide ver ni descargar la conversación. El Traductor no cambia: solo admite dos hablantes.

### Pendiente

Falta comprobarlo en el navegador con la base de datos actualizada («Actualizar Modulo»): sesión con tres hablantes renombrados, reapertura, detalle y exportación.
