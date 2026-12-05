---
title: "Sesión del Transcriptor de archivos en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Sesión del Transcriptor de archivos en el Asistente IA

## Resumen

El Transcriptor tiene ya su pantalla de trabajo: se sube un archivo de audio, el navegador lo transcribe por hablantes con tiempos y el resultado se guarda en la transcripción.

## Descripción

### Contexto

El listado de transcripciones ya permitía crear, ver y exportar, pero no había forma de rellenarlas con el contenido de un audio.

### Porqué

Completar el bloque del Transcriptor: la transcripción se hace en el navegador con los modelos locales, de modo que el audio no sale del equipo y solo se guarda el texto.

### Detalle

- Nueva pantalla de sesión por transcripción: aviso de consentimiento, elección del motor de voz entre los instalados, progreso, cancelación y lista de segmentos con hablante y tiempos. Admite hasta 60 minutos por trozos en `.wav` y `.mp3` con los navegadores que lo permiten (30 minutos en el resto).
- Guardar reemplaza los segmentos anteriores en una sola operación, con topes de 5000 segmentos y 1 MB de texto. Solo el dueño de la transcripción puede abrir la sesión o guardar.
- Un archivo completo se guarda solo; si se cancela o falla, un botón permite guardar lo transcrito.
- Las dos rutas nuevas se activan al ejecutar «Actualizar Modulo». Todavía no hay botón «Sesión» en el listado y aún no se ha probado contra una base de datos real ni en el navegador.
