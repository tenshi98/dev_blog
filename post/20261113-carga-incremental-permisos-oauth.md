---
title: "Permisos, rutas y accesos OAuth con carga incremental"
tags:
  - listados
  - datatables
  - permisos
---

# Permisos, rutas y accesos OAuth con carga incremental

## Resumen

Los listados de permisos, de rutas de un permiso y las pestañas de clientes y accesos OAuth de un token cargan más filas al llegar a la última página, y ahora tienen búsqueda, orden y paginado.

## Descripción

### Contexto

Estas listas seguían limitadas a 2500 filas: las dos de permisos agrupaban por categoría/controlador con filas de cabecera y las de OAuth no usaban el plugin de tablas.

### Porqué

Completar la migración de carga incremental (ADR-0022) a las listas que se habían dejado fuera.

### Descripción

Las cabeceras de grupo pasan a ser una columna ("Categoría", "Controlador") que se puede ordenar y buscar. Las sub-listas OAuth y las rutas cargan por GET sobre su ruta `updateList`.

## Contenido del cambio

Misma barra "Cargar más / Cargar todo" y carga automática en la última página que el resto de listados.

## Notas

Cambia la apariencia de los listados de permisos y rutas (sin filas de grupo). Sin cambios de rutas ni de installers.
