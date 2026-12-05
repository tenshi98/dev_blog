---
title: "Pruebas con alcance acotado y revisión general al cerrar el proyecto"
tags:
  - proceso
  - pruebas
---

# Pruebas con alcance acotado y revisión general al cerrar el proyecto

## Resumen

Cada tarea ejecuta solo sus pruebas y las de los módulos que toca; todas las pruebas se ejecutan juntas una sola vez al terminar el proyecto.

## Descripción

### Contexto

Hasta ahora cada tarea repetía la ejecución de todas las pruebas del módulo, con mucho tiempo y consumo por tarea.

### Porqué

Una ejecución completa por tarea cuesta mucho y repite lo mismo; hecha al final, detecta igualmente los fallos entre módulos.

### Descripción

Se añade la regla a las instrucciones del tester, a las reglas generales, a la guía de proyectos y a la receta de cierre, y una tarea final de revisión general en el proyecto del asistente de correos.

## Contenido del cambio

El tester ejecuta solo su suite y las de los módulos afectados. Al terminar todas las tareas de un proyecto se hace una revisión general con todas las suites juntas y su resultado queda registrado antes de cerrar el proyecto.

## Notas

Sin breaking changes. Excepción: si un cambio toca código compartido, se ejecutan también las pruebas de los módulos afectados. Aplica a este proyecto y a los futuros.
