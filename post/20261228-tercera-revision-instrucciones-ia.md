---
title: "Guías de IA contrastadas con el código"
tags:
  - documentacion
  - ia
---

# Guías de IA contrastadas con el código

## Resumen

Se revisaron de nuevo las guías que usan los agentes de IA y se corrigieron las que no coincidían con la aplicación real.

## Descripción

### Contexto

Las revisiones anteriores resolvieron contradicciones entre guías. Faltaba comprobar si lo que dicen coincide con el código.

### Porqué

Una guía desfasada lleva a duplicar funciones, copiar ejemplos incompletos o dar por fallidas comprobaciones correctas.

### Descripción

Se compararon las guías con el código y con el estado de las decisiones de arquitectura, y se corrigió cada diferencia.

## Contenido del cambio

- Antes de escribir una función nueva, los agentes buscan también en la carpeta de funciones compartidas.
- Los ejemplos de listados incluyen la carga por bloques.
- La lista de decisiones de arquitectura vigentes está completa.
- El inventario de módulos refleja los controladores, pruebas y widgets que existen.
- Dos comprobaciones automáticas dejan de dar falsos errores.

## Notas

Sin breaking changes ni acción requerida. No cambia código de la aplicación.
