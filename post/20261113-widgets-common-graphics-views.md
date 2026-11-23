---
title: "Nuevos widgets de UI: countdown, progreso, carrusel, graficos y componentes"
tags:
  - widgets
  - php
---

# Nuevos widgets de UI: countdown, progreso, carrusel, graficos y componentes

## Resumen

Se completan `UIWidgetsCommon` (cuenta regresiva, estado vacio, progreso, carrusel, copiar al portapapeles), `UIWidgetsGraphics` (multiserie, donut, radialBar, sparkline) y `UIWidgetsViews` (timeline, stepper, avatarStack, table_v8 con fila expandible).

## Descripción

### Contexto

Existian stubs que no cumplian la especificacion del proyecto `functions-vendors-expansion`.

### Porqué

Implementar TASK-012 y TASK-013 segun `specs/functional.md`.

### Descripción

Se reescribieron los widgets en `vendors/application/functions/UIWidgets{Common,Graphics,Views}.php`, con salida escapada, errores via `alertPostData` y los graficos delegando en `generateApexChart`. `php -l` OK.

## Contenido del cambio

Los widgets imprimen HTML Bootstrap listo para usar; los graficos devuelven el mismo tipo de salida que `generateApexChart`.

## Notas

`table_v8($arrData, ['header' => [...]])` imprime filas con detalle desplegable (`colspan`, JS inline, sin dependencias nuevas); las filas con clave `detalle` muestran boton ▸/▾. Los stubs previos de WC-*/GR-* cambian de contrato (nunca siguieron la spec).

## Correcciones post-revision

Tras la revision de tester y reviewer se corrigieron (aprobado por el usuario): `sumarMeses`/`restarMeses` recortan a fin de mes (31-ene +1 mes = 29-feb-2024); `slugUrl` devuelve solo minusculas (`nandu-grande`); `validarFechaFutura` con `$IncluirHoy=true` acepta hoy; `generateApexChart` escapa el titulo con `json_encode(JSON_HEX_*)`/`ENT_QUOTES` y valida `$type`/`$height`; `tareasServer` rechaza `$Type` desconocido sin ejecutar shell; `_apexOverride` no emite `var ov = ;` si falla `json_encode`; `_widgetId` usa `random_bytes`; `stepper` castea `(string)$num`. Firmas publicas sin cambios. `php -l` OK.
