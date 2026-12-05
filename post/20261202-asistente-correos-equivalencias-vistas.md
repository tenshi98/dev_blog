---
title: "Asistente de correos: ya se pueden gestionar las equivalencias desde la ficha"
tags:
  - asistente-correos
  - frontend
  - equivalencias
---

# Asistente de correos: ya se pueden gestionar las equivalencias desde la ficha

## Resumen

La pestaña Equivalencias de una automatización muestra la lista (con carga de más filas y filtros) y permite ver, crear y editar equivalencias, e importar la semilla.

## Descripción

### Contexto

El backend de Equivalencias ya existía, pero faltaban las pantallas.

### Porqué

Corregir a mano qué lugar corresponde a un texto de correo sin tocar la base de datos.

### Descripción

Seis vistas nuevas (lista, filas, detalle, alta, edición y filtro) y dos botones en la ficha (Filtrar e Importar semilla). Ningún identificador viaja en claro, el detalle es solo de lectura y toda salida va escapada.

## Contenido del cambio

Una equivalencia no se borra: se desactiva. Se puede filtrar por texto, estado, revisión y salud baja, e importar la semilla de la regla de lugares (muestra cuántas se crearon y cuántas se omitieron).

## Notas

Pendiente revisión visual en navegador. En texto y lugar, Enter inserta un salto que el servidor rechaza.
