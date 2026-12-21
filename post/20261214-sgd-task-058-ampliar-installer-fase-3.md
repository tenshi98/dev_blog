---
title: "Installer documental ampliado para la Fase 3"
tags:
  - sistema-gestion-documental
  - installer
  - documental
---

# Installer documental ampliado para la Fase 3

## Resumen
El módulo documental ya puede instalar el esquema, los permisos y las rutas de tareas, cuadro de clasificación, descriptores, expedientes, búsqueda, reportes y respaldos.

## Descripción
`documentalInstaller` pasa de 12 a 24 tablas y de 8 a 16 permisos, con 77 rutas nuevas, 11 controladores más registrados para la desinstalación, los índices (incluido el FULLTEXT del índice de búsqueda) y la semilla de los 4 estados de tarea. La instalación sigue siendo repetible: dos ejecuciones seguidas dejan los mismos conteos, y la desinstalación retira todo lo propio del módulo. Detalle técnico en `docs/history/2026-12-14_sgd-task-058-ampliar-installer-fase-3--developer.md`. Los controladores y vistas de la Fase 3 llegan en las tareas siguientes.

## Nota de documentación
El README del módulo documental refleja ya las 24 tablas, 16 permisos y 161 rutas del installer.
