---
title: "Instalador del módulo ciudadanos"
tags:
  - sistema-gestion-documental
  - ciudadanos
  - installer
---

# Instalador del módulo ciudadanos

## Resumen
Ya existe el instalador del módulo ciudadanos, que prepara las tablas, permisos y rutas del portal ciudadano.

## Descripción

### Contexto
El portal ciudadano de la Fase 4 aún no tenía dónde guardar cuentas, formularios ni solicitudes.

### Porqué
Sin estas tablas y permisos no se pueden construir las pantallas de administración ni el sitio del portal.

### Descripción
Al instalar el módulo se crean 7 tablas, 4 permisos y sus rutas; se puede instalar varias veces sin duplicar nada y desinstalar sin dejar residuos. Se añade además un script para crear el usuario de base de datos del portal con permisos mínimos (la clave la define quien despliega).

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-075-ciudadanos-installer--developer.md`. Verificado por CLI; no verificado en navegador.
