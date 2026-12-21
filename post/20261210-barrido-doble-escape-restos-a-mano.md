---
title: "Corregidos los últimos restos de doble escape en cron, pruebas del sistema y botones con nombre"
tags:
  - frontend
  - fix
  - cron
  - root_plataforma
  - documental
---

# Corregidos los últimos restos de doble escape en cron, pruebas del sistema y botones con nombre

## Resumen
El mensaje de las ejecuciones de cron, la pantalla de pruebas de funciones y los botones que reciben un nombre (cron, adjuntos de documental, pruebas del sistema) ya muestran y envían el texto tal como se escribió.

## Descripción

### Contexto
Quedaban cuatro vistas con texto mezclado u original ya escapado por el framework, y botones cuyo nombre llegaba a JavaScript con entidades (`&lt;`) o rompía el botón con una comilla simple.

### Porqué
Cerrar el barrido de doble escape con el patrón de `docs/architecture/ui/output-escaping.md`, uno a uno y con renderizado real antes y después.

### Descripción
El mensaje de las ejecuciones se recorta sobre el texto original (ya no puede cortar una entidad). En la pantalla de pruebas de funciones cada parte se escapa una sola vez. Los botones de cron, adjuntos y pruebas del sistema pasan el nombre original a JavaScript; en pruebas del sistema además se cerró una inyección con una comilla simple en el nombre. Las promociones de reservas de servicios no cambian: su valor es numérico y no puede llevar entidades. Evaluados los botones con Node (de 0 a 5 de 5 valores correctos en cron y adjuntos, de 2 a 10 de 10 en pruebas del sistema) y 26 suites de los módulos tocados, idénticas a antes.

## Contenido del cambio
Cinco vistas de `cron`, `documental` y `root_plataforma`.

## Notas
Sin probar en navegador. Queda pendiente `Fnc_FormInputs` (`Value`), `reservas_espacios` y la comparación de resultados de `testeos-funciones`, que da "diferencias" con valores que llevan `<` o `"`. Ver `2026-12-10_barrido-doble-escape-restos-a-mano--developer.md`.
