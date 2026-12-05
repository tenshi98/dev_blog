---
title: "Guardado del resumen local y traducción por turno en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-1
---

# Guardado del resumen local y traducción por turno en el Asistente IA

## Resumen

El detalle de la conversación muestra el resumen y el acta guardados, existe el endpoint para guardar un resumen generado en el navegador y la sesión puede traducir cada turno.

## Descripción

### Contexto

El resumen remoto ya se generaba, pero el detalle no lo leía y no había vía para el modo local. La sesión no guardaba traducciones.

### Porqué

Completar el resumen/acta (A1-1) y empezar la traducción en sesión (A1-3).

### Descripción

- Nuevo `POST .../sesion/resumenGuardar` (nivel 2, dueño, topes y saneado); hasta que exista el modo local responde 409.
- Interruptor «Traducir cada turno» (apagado por defecto) y selector de idioma destino; si no hay traductor o modelo descargado avisa y no se activa.
- Cada turno guarda su `Traduccion` (hasta 2000 caracteres).
- Pendiente de validar en navegador y con base de datos; tests y revisión en curso.
