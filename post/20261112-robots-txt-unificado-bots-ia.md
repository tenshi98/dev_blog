---
title: "robots.txt unificado y bloqueo de bots de IA"
tags:
  - seguridad
  - seo
---

# robots.txt unificado y bloqueo de bots de IA

## Resumen

Los 8 robots.txt del proyecto son ahora idénticos y bloquean a los robots de IA (ChatGPT, Gemini, Claude, Perplexity y otros).

## Descripción

### Contexto

Había dos variantes distintas entre el admin y los sitios web.

### Porqué

Mantener una sola política de robots en todos los sitios y evitar el uso del contenido por crawlers de IA.

### Descripción

Se tomó la versión más completa (admin) y se añadió un grupo con `Disallow: /` para unos 38 User-Agent de IA.

## Contenido del cambio

Todos los sitios comparten ahora las mismas reglas.

## Notas

robots.txt es una indicación voluntaria; para bloquear bots que la ignoren hace falta filtrar por User-Agent en el servidor. Sin breaking changes.
