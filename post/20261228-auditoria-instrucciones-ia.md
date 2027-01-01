---
title: "Las guías para la IA vuelven a coincidir con el código"
tags:
  - documentacion
  - ia
---

# Las guías para la IA vuelven a coincidir con el código

## Resumen

Se revisaron las instrucciones que usan los agentes de IA y se corrigieron las que contradecían el código.

## Descripción

### Contexto

Las guías y skills se escribieron en distintos momentos y el código siguió avanzando.

### Porqué

Una guía desfasada lleva a la IA a recortar exportaciones, a rechazar código correcto o a leer el método equivocado.

### Descripción

Se contrastaron `AGENTS.md`, las skills y la documentación de arquitectura con el código, y se corrigieron las diferencias.

## Contenido del cambio

- La exportación a PDF figura como disponible y el tope de Excel es el real.
- La guía de escape de salida sigue la norma vigente (ADR-0042).
- Las referencias al código nombran el método en lugar del número de línea.

## Notas

Sin breaking changes ni acción requerida. No cambia código de la aplicación.
