---
title: "El instalador del Asistente IA registra Análisis, OCR e Informe de uso y siembra tres modelos nuevos"
tags:
  - asistenteIA
  - asistente_ia_v2
  - instalador
---

# El instalador del Asistente IA registra Análisis, OCR e Informe de uso y siembra tres modelos nuevos

## Resumen

El módulo ya declara los permisos y rutas de Análisis de texto, OCR e Informe de uso, el catálogo incluye dos modelos de lenguaje locales y NLLB, y las opciones del sistema conocen el modo del copiloto local.

## Descripción

**Contexto.** Las tablas de Análisis y OCR ya estaban creadas, pero el módulo no tenía permisos ni rutas para ellas, ni modelos para el copiloto local ni para el traductor NLLB.

**Porqué.** Es la base de la Fase 3: sin permisos y rutas no se pueden crear las pantallas, y sin modelos sembrados el administrador no puede descargarlos desde la pantalla de modelos.

**Detalle.**

- Tres permisos nuevos en la categoría Asistente IA, con sus rutas: Análisis de texto y OCR (listado, filtro, detalle, crear, editar y borrar) e Informe de uso (filtro y búsqueda).
- Catálogo de modelos: Qwen2.5-0.5B-Instruct (Apache-2.0, ~483 MB), SmolLM2-360M-Instruct (Apache-2.0, ~273 MB) y NLLB-200 distilled 600M (CC-BY-NC-4.0, solo uso interno o no comercial, ~917 MB). Todos quedan pendientes de descarga, con revisión y huellas fijadas.
- Nuevas opciones del sistema: modo del copiloto (1 remoto por defecto) y modelo local (`llm-qwen2.5-0.5b` por defecto).
- Para ver los cambios hay que pulsar «Actualizar Modulo». Las pantallas de Análisis, OCR e Informe de uso llegan en las siguientes tareas.
