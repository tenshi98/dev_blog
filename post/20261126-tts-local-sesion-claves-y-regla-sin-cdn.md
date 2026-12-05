---
title: "Plan para que la voz local se pueda elegir en el Traductor"
tags:
  - asistenteIA
  - asistente_ia_v2
  - tts
---

# Plan para que la voz local se pueda elegir en el Traductor

## Resumen

Se planifican dos tareas nuevas para que la voz local Supertonic-3 aparezca como elegible en el Traductor, y se aclara la regla de «sin terceros» para permitir enlaces de licencia.

## Descripción

### Contexto

La voz del modelo ya estaba descargable, pero la pantalla del Traductor no la veía instalada porque el modelo no figuraba en la lista de modelos que se consultan al abrir la sesión.

### Qué se hará

Dos tareas: añadir `tts-local` a esa lista y actualizar la prueba que cuenta las claves (de 7 a 8). Las tareas de elección de voz, uso en la pantalla y verificación final esperan a estas dos.

### Regla de terceros

La comprobación de «sin jsDelivr ni Hugging Face» en el JS y las vistas se aplica a cargas de recursos. Los enlaces de texto a la licencia de Supertonic-3 están admitidos.

Registro técnico: `docs/history/2026-11-26_tasks-tts-local-sesion-claves-y-regla-sin-cdn-asistente-ia-v2--architect.md`.
