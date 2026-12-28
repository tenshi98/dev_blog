---
title: "Participantes de una tarea y borrado de tareas"
tags:
  - sistema-gestion-documental
  - documental
  - tareas
---

# Participantes de una tarea y borrado de tareas

## Resumen
Una tarea ya admite agregar y quitar participantes, y las tareas creadas desde la pantalla ya se pueden borrar si nadie más ha actuado en ellas.

## Descripción

### Contexto
Las tareas del módulo documental tenían participantes fijos desde su creación, y borrar una tarea nunca funcionaba porque su recorrido propio no se puede borrar.

### Porqué
El creador necesita sumar o retirar personas de una tarea en curso, y poder deshacer una tarea creada por error.

### Descripción
El creador puede agregar a un usuario activo (dentro de la política de remisión, hasta 20 participantes): entra Pendiente y recibe el documento en su bandeja Informados. También puede quitar a quien aún no terminó, siempre que la tarea conserve a alguien; si los demás ya habían terminado, la tarea queda terminada. Solo el creador gestiona participantes y solo mientras la tarea no esté terminada. Además, el borrado de una tarea ahora elimina también su recorrido cuando todo él es del creador; si otros usuarios ya actuaron, sigue sin permitirse. Detalle técnico en `docs/history/2026-12-14_sgd-task-063-documental-tareas-participantes--developer.md`.

## Contenido del cambio
La suite de participantes (171 casos) y la de tareas (349 casos) pasan sin fallos y no dejan datos de prueba. Queda pendiente mostrar la lista de participantes dentro de la pantalla de la tarea y decidir qué hacer con tres rutas de participantes que el instalador ya registró sin función asociada.
