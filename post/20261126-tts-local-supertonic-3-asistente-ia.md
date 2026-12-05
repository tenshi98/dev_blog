---
title: "Voz local Supertonic-3 en el Traductor del asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - tts
---

# Voz local Supertonic-3 en el Traductor del asistente IA

## Resumen

El Traductor puede leer la traducción con un modelo de voz local (Supertonic-3), además de la voz del navegador, con aviso de licencia y nota de voz generada por IA.

## Descripción

### Contexto

El usuario aceptó Supertonic-3 (licencia OpenRAIL-M) y su prueba en el navegador salió bien. Faltaba el modelo en el catálogo, el código de síntesis y los avisos que exige la licencia.

### Detalle

- El catálogo de modelos incluye `tts-local` (revisión fijada y 16 archivos con sus huellas, unos 198 MiB).
- El código sabe cargar el modelo desde la ruta local, sintetizar por bloques de hasta 300 caracteres y reproducir con cancelación; el catalán y los idiomas sin voz del modelo usan la voz del sistema.
- La pantalla del Traductor ofrece elegir motor y una de las 10 voces predefinidas, con la nota «Voz generada por IA» y el enlace a la licencia.
- La vista del detalle de modelos muestra el aviso de licencia y atribución a Supertone Inc.
- Se guarda una copia exacta del texto oficial de la licencia en el módulo.

### Estado

La voz del modelo aún no es elegible en pantalla: falta registrar `tts-local` entre los modelos que la sesión entrega al navegador (hueco anotado para el architect). Faltan además las pruebas de audio en navegador.
