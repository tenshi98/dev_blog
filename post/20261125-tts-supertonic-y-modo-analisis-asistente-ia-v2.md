---
title: Voz local con Supertonic-3 y análisis de texto completo en el asistente IA
tags:
  - asistente-ia
  - tts
  - licencias
  - sdd
---

# Voz local con Supertonic-3 y análisis de texto completo en el asistente IA

## Resumen

El traductor del asistente IA leerá las traducciones con un modelo de voz local, Supertonic-3, en nueve idiomas (el catalán sigue con la voz del sistema). Su licencia permite uso comercial pero exige avisar de que la voz es generada por IA y respetar una lista de usos prohibidos. Además se planifican las hojas que faltaban para que la pantalla de análisis de texto analice y guarde.

## Descripción

### Contexto

El modelo de voz previsto (Kokoro) se descartó porque su fonemizador incluye eSpeak NG con licencia GPL-3.0. El usuario eligió Supertonic-3. Por otro lado, la pantalla de análisis de texto cargaba pero su lógica en el navegador no estaba planificada en ninguna tarea.

### Porqué

Antes de programar hay que dejar claras las condiciones de la licencia (BigScience OpenRAIL-M) y el plan de trabajo, para que nadie tenga que decidir sobre la marcha.

### Detalle

- Se propone un registro de decisión nuevo (ADR-0032, pendiente de aceptación) que cambia Kokoro por Supertonic-3.
- La licencia permite copiar, modificar y usar comercialmente el modelo, pero prohíbe usos como suplantar personas, decisiones automatizadas con efecto legal, consejo médico o uso en justicia, fuerzas del orden e inmigración, y obliga a indicar que el audio es generado por una máquina, a conservar el copyright de Supertone Inc. y a entregar copia de la licencia. No hay choque con un traductor interno; sí habrá aviso visible en la pantalla, en el catálogo de modelos y en el README.
- El plan de la voz pasa a 11 tareas (con una prueba en navegador como primera verificación) y el del análisis de texto suma 5 (arranque, analizar, mostrar, guardar y pruebas).
- Se confirman el tope de 80.000 caracteres del texto a analizar y los marcadores de «sin analizar» del registro nuevo.
- No se ha escrito código: queda esperar la aceptación del usuario.
