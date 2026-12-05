---
title: "Validación del modo y del modelo local del asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - sistema
---

# Validación del modo y del modelo local del asistente IA

## Resumen

Al guardar las opciones del sistema se comprueba el modo del asistente (1 a 3) y el modelo local elegido.

## Descripción

### Contexto

Las opciones de modo y modelo local ya existían pero aceptaban cualquier valor.

### Detalle

El modo debe ser 1, 2 o 3 y el modelo local un nombre válido de hasta 48 caracteres. Con modo local o automático el modelo debe existir en el catálogo como modelo de generación, y con modo local debe estar ya descargado; en automático se puede guardar uno sin descargar. Con modo remoto solo se revisa el formato. Se aplica igual desde Opciones del sistema y desde Core del sistema.
