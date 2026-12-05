---
title: "Análisis de texto del asistente IA: mantenedor y sesión"
tags:
  - asistenteIA
  - asistente_ia_v2
  - analisis
---

# Análisis de texto del asistente IA: mantenedor y sesión

## Resumen

Se añade el mantenedor de análisis de texto del Asistente IA (listar, crear, ver, editar y borrar) y el sub-controlador de sesión que guarda el resultado. Cada usuario ve solo sus análisis.

## Descripción

### Contexto

La tabla, los permisos, las rutas del CRUD y las herramientas de análisis en el navegador ya existían; faltaban los controladores, las vistas y las pruebas.

### Porqué

Permitir pegar un texto, elegir la tarea (sentimiento, entidades o resumen), analizarlo con modelos locales y guardar el resultado.

### Descripción

- Controlador `asistenteIAAnalisisListado` y sus 7 vistas, con filtro por título y tarea y aviso de que el texto se guarda en el servidor.
- Controlador `asistenteIAAnalisisSesion` con la pantalla (solo el dueño, con aislamiento COOP/COEP) y el guardado del resultado (JSON de hasta 1 MB, transaccional, con límite de peticiones y auditoría sin contenido).
- Dos rutas nuevas de sesión; hay que ejecutar «Actualizar Modulo».
- Dos suites de pruebas nuevas (88 y 57 casos).

## Contenido del cambio

El mantenedor queda listo. La pantalla de análisis carga, pero la lógica de navegador que ejecuta el análisis y envía el resultado todavía no existe (hoja pendiente), y el resumen con LLM local espera a otra tarea.

## Notas

Sin breaking changes. Acción requerida: «Actualizar Modulo» para registrar las rutas de sesión.
