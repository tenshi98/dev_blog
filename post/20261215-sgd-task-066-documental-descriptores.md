---
title: "Descriptores por tipo documental"
tags:
  - sistema-gestion-documental
  - documental
  - descriptores
---

# Descriptores por tipo documental

## Resumen
Ya se pueden administrar los descriptores (datos adicionales) de cada tipo documental: crear, ver, editar, filtrar y borrar.

## Descripción

### Contexto
Los tipos documentales necesitan datos adicionales propios (por ejemplo, número de contrato o fecha de vigencia), pero no había pantalla para definirlos.

### Porqué
Cada tipo de documento recoge información distinta, y hay que poder configurarla sin tocar el sistema.

### Descripción
Un listado con filtros permite crear descriptores indicando el tipo documental, el nombre (único dentro del tipo), el tipo de dato (texto, número, fecha o lista), si es obligatorio y el orden. Un descriptor que ya tiene valores en documentos no se puede borrar: se inactiva.

## Contenido del cambio
Controlador `documentalDescriptores`, 7 vistas y la suite `documentalDescriptoresTesting` (491 casos, 0 fallos, ejecutada por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-066-documental-descriptores--developer.md`. No verificado en navegador.
