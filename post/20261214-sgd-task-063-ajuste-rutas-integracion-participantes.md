---
title: "Participantes de tarea integrados en la edición"
tags:
  - sistema-gestion-documental
  - documental
  - tareas
---

# Participantes de tarea integrados en la edición

## Resumen
La lista de participantes aparece ahora dentro de la edición de la tarea, con los botones para agregar y quitar.

## Descripción

### Contexto
La gestión de participantes existía en el servidor pero ninguna pantalla la mostraba, y el instalador registraba tres rutas sin función.

### Porqué
Para que el creador pueda usarla y para dejar el instalador coherente con el código.

### Descripción
Al editar una tarea se ve la lista de participantes; el creador puede agregar (en una ventana aparte) o quitar, según su nivel de acceso. Se quitaron del instalador las rutas sin función; la reinstalación del módulo queda para el despliegue. El detalle de solo lectura de la tarea no cambia. Detalle técnico en `docs/history/2026-12-14_sgd-task-063-ajuste-rutas-integracion-participantes--developer.md`, que corrige el registro `docs/history/2026-12-14_sgd-task-063-documental-tareas-participantes--developer.md`.

## Contenido del cambio
Las suites de participantes (170 casos) y de tareas (354 casos) pasan sin fallos. No se probó en navegador.
