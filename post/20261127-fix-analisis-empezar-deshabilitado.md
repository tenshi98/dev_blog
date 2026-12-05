---
title: "Corregido el botón Empezar deshabilitado en Análisis de texto"
tags:
  - asistenteIA
  - fix
---

# Corregido el botón Empezar deshabilitado en Análisis de texto

## Resumen

Al recargar una sesión de Análisis de texto el botón "Empezar" quedaba deshabilitado aunque el consentimiento estuviera marcado.

## Descripción

### Contexto

El botón dependía del check de consentimiento, sincronizado solo al montar.

### Porqué

El navegador restaura el check tras el montaje, sin avisar.

### Descripción

Se resincroniza el botón al mostrar la página y al terminar de cargar (`asistente.sesion.js`).

## Contenido del cambio

"Empezar" se habilita correctamente al recargar o volver a la sesión.

## Notas

Sin breaking changes ni acción requerida.
