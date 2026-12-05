---
title: "El Traductor guarda tiempos, se exporta como TXT, SRT y VTT y acepta audio subido"
tags:
  - asistenteIA
  - asistente_ia_v2
  - traductor
---

# El Traductor guarda tiempos, se exporta como TXT, SRT y VTT y acepta audio subido

## Resumen

Las conversaciones del Traductor ya guardan cuándo habló cada persona, se pueden descargar como TXT, SRT o VTT desde su detalle y se puede subir un audio grabado para traducirlo.

## Descripción

### Contexto

El Traductor solo funcionaba con el micrófono y no dejaba nada descargable, mientras que Conversaciones ya tenía tiempos y exportación.

### Porqué

Para igualar ambas pantallas: poder sacar subtítulos de una conversación traducida y procesar un audio ya grabado.

### Detalle

- Cada turno guarda su inicio y su fin. Hace falta ejecutar «Actualizar Modulo» para crear las columnas y la ruta nueva.
- En el detalle aparecen los enlaces TXT, SRT y VTT. El archivo lleva el texto original con «Hablante A» y «Hablante B»; la traducción no se incluye por ahora.
- La pantalla del Traductor tiene un control para subir audio (.wav, .mp3, .m4a, .ogg, .webm, hasta 30 minutos y 100 MB) con barra de progreso y botón para cancelar. El audio se procesa en el navegador y no se envía al servidor; mientras dura la subida no se lee la traducción en voz alta.
- La detección de voz de la sesión usa Silero cuando está instalado y cae a la de energía si no; esto afecta también a Conversaciones. Falta comprobarlo en un navegador real.
- No se ha probado contra la base de datos ni en el navegador; las pruebas automáticas del módulo pasan sin casos fallidos.

Registro técnico: `docs/history/2026-11-25_task-027-traductor-exportar-tiempos-audio--developer.md`.
