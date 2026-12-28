---
title: "Reservas de servicios: apellido del trabajador, agenda y colores de estado"
tags:
  - reservas-servicios
  - agenda
  - informes
---

# Reservas de servicios: apellido del trabajador, agenda y colores de estado

## Resumen
Los bloqueos muestran nombre y apellido del trabajador, la agenda vuelve a mostrar el calendario al filtrar y los estados usan los colores configurados. Agenda, informe y solicitudes separan el filtro y los resultados en dos pantallas.

## Descripción

### Contexto
El módulo de reservas de servicios tenía el trabajador solo con nombre, una agenda que no dibujaba resultados y estados sin sus colores.

### Porqué
Corregir esos defectos y alinear los filtros con el resto de los informes del sistema.

### Descripción
El trabajador se muestra con nombre y apellido en la tabla, el filtro y los formularios de bloqueos (y en los filtros de agenda e informe). El calendario de la agenda ahora se dibuja tras filtrar, y sus reservas usan el color del estado. En informe y solicitudes la columna Estado usa el color y el fondo definidos en Estados. Cada transacción muestra primero el filtro y, al filtrar, los resultados con un botón Volver. Pruebas por CLI sin fallos propios; falta comprobar en navegador.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_reservas-servicios-correcciones-bloqueos-agenda-informe-solicitudes--developer.md`.

## Notas
Sin breaking changes ni acción requerida.
