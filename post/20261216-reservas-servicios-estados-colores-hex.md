---
title: "Colores de los estados de reserva en formato hexadecimal"
tags:
  - reservas_servicios
  - instalador
  - estados
---

# Colores de los estados de reserva en formato hexadecimal

## Resumen
El instalador crea los 15 estados con colores hexadecimales, igual que al crearlos o editarlos desde la pantalla.

## Descripción

### Contexto
Los estados se sembraban con clases de color (`bg-warning`) y la pantalla los guarda como `#RRGGBB`.

### Porqué
Que los datos instalados sean los mismos que los de la pantalla.

### Descripción
Cada estado trae su color y su color claro en hex. Las instalaciones existentes con los valores antiguos se actualizan al volver a ejecutar el instalador; los colores que alguien ya editó no se tocan. Pendiente: la agenda, el listado y el informe aún leen el color como clase, por lo que mostrarán el color por defecto.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_reservas-servicios-estados-colores-hex--developer.md`. Verificado con `php -l`; no se ejecutó el instalador ni la suite.
