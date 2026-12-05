---
title: "Corregido Empezar bloqueado en Análisis de texto con Resumen"
tags:
  - asistenteIA
  - fix
---

# Corregido Empezar bloqueado en Análisis de texto con Resumen

## Resumen
Con la tarea Resumen el botón "Empezar" no se habilitaba aunque el modelo estuviera descargado.

## Descripción

### Contexto
La pantalla comprueba que el modelo esté instalado con la lista que entrega el servidor.

### Porqué
Esa lista no incluía los modelos de lenguaje del resumen.

### Descripción
Se añaden los LLM locales a la lista y se incluye el configurado en la sesión.

## Contenido del cambio
"Empezar" se habilita para Resumen cuando el modelo está descargado.

## Notas
Sin breaking changes ni acción requerida.
