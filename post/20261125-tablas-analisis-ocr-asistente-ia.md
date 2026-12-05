---
title: "Nuevas tablas para Análisis de texto y OCR en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - base-de-datos
---

# Nuevas tablas para Análisis de texto y OCR en el Asistente IA

## Resumen

El instalador del Asistente IA ya prepara dos tablas nuevas, una para guardar análisis de texto y otra para guardar lecturas OCR. Todavía no hay pantallas que las usen.

## Descripción

### Contexto

Las próximas funciones de la Fase 3 (Análisis de texto y OCR) necesitan dónde guardar sus resultados.

### Porqué

Dejar la base de datos lista antes de construir los listados y las sesiones.

### Detalle

- Tabla de análisis: título, tarea (sentimiento, entidades o resumen), texto de origen, resultado, modelo y fecha.
- Tabla de OCR: título, archivo, texto reconocido, modelo y fecha.
- Cada tabla lleva un índice por usuario y fecha para sus listados.
- Hace falta ejecutar «Actualizar Modulo» para crearlas; se puede repetir sin problema.
- Su prueba en base de datos real queda a cargo del usuario.
