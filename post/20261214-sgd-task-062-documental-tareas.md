---
title: "Tareas vinculadas a documentos y tablero"
tags:
  - sistema-gestion-documental
  - documental
  - tareas
---

# Tareas vinculadas a documentos y tablero

## Resumen
El módulo documental ya tiene la pantalla de tareas: se crean desde un documento para uno o varios usuarios, cada uno cambia su estado, se pueden reasignar y hay un tablero por estado.

## Descripción

### Contexto
Las tablas y los permisos de tareas existían, pero no había pantallas ni lógica.

### Porqué
El pliego pide asignar trabajo a partir de un documento, con plazo, seguimiento por participante y recorrido propio.

### Descripción
Una tarea tiene título, descripción, fecha límite y un documento. Los participantes trabajan en paralelo y reciben el documento en su bandeja Informados. Cada uno cambia su estado (Pendiente, En progreso, Bloqueada, Terminada) y la tarea termina cuando todos terminan. Un participante puede reasignar su lugar a otros usuarios con un comentario. El tablero muestra cuatro columnas con botones para cambiar el estado, sin arrastrar y apto para móvil. Detalle técnico en `docs/history/2026-12-14_sgd-task-062-documental-tareas--developer.md`.

## Contenido del cambio
Una suite de 344 casos cubre las rutas, los permisos, el alta con participantes, la edición, el cambio de estado, la reasignación, los filtros y las vistas, y comprueba que no quedan datos de prueba. Queda por decidir cómo se borra una tarea: hoy no se puede borrar una tarea ya creada, porque su recorrido es solo inserción.
