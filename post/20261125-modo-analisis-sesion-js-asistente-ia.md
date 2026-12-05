---
title: "Análisis de texto en el navegador del asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - analisis
---

# Análisis de texto en el navegador del asistente IA

## Resumen

La pantalla de análisis de texto ya funciona: analiza con modelos locales, muestra el resultado y lo guarda.

## Descripción

### Contexto

La pantalla existía pero no ejecutaba ningún análisis.

### Porqué

Completar el análisis de texto (sentimiento y entidades) con guardado del resultado.

### Descripción

Se añadió el modo análisis al script de las pantallas de sesión y sus pruebas automáticas.

## Contenido del cambio

Al abrir un análisis se pide consentimiento y, solo si el modelo está instalado en el catálogo, se puede empezar; la primera vez se avisa de la descarga (unos 170 a 180 MB). Analizar muestra el progreso por trozos y se puede cancelar. El resultado se ve como texto plano (sentimiento global y por trozo, o entidades agrupadas por tipo) y se guarda reemplazando el anterior, con enlace al listado. El resumen sigue pendiente.
