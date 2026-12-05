---
title: "Subir un audio grabado en Conversaciones"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Subir un audio grabado en Conversaciones

## Resumen

La pantalla de Conversaciones del Asistente IA permite subir un audio ya grabado y obtener sus turnos transcritos, con el audio procesado solo en el navegador.

## Descripción

### Contexto

Hasta ahora las conversaciones solo se podían transcribir hablando al micrófono.

### Porqué

Permitir transcribir reuniones o llamadas grabadas sin enviar el audio al servidor y sin que un archivo enorme bloquee el navegador.

### Detalle

- Nuevo control «Subir audio grabado» (.wav, .mp3, .m4a, .ogg, .webm) con barra de progreso y botón para cancelar.
- Tope de 30 minutos y 100 MB; si se excede se avisa y no se decodifica. En los casos en que se admitan hasta 60 minutos (Transcriptor), se leerá el audio por trozos si el navegador lo permite (hoy WAV y MP3); si no, se aplica el tope de 30 minutos con un aviso.
- Cada intervención se separa por hablante, se transcribe, se traduce si la traducción está activa y se guarda como turno con sus tiempos dentro del archivo.
- Mientras se procesa el archivo, el micrófono queda en pausa. Al cancelar se conservan los turnos ya guardados.
- Pendiente: probarlo con un audio real en navegador.
