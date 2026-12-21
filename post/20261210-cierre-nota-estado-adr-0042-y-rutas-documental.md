---
title: "ADR-0042: cierre del punto 9 y rutas del documental"
tags:
  - docs
  - seguridad
---

# ADR-0042: cierre del punto 9 y rutas del documental

## Descripción

### Contexto
El ADR-0042 seguía dando la ampliación a `UIFormInputs` como «en curso», y el inventario de módulos contaba 75 rutas para el documental cuando son 78.

### Porqué
Los ADR aceptados no se reescriben, así que el cierre se anota con una segunda nota de estado al final.

### Detalle
La nota declara cerrada la implementación del punto 9 (plantillas, `UIFormInputs` y `checkData`, `formSelectDepend`, instalador y casillas, `Evento` de reservas, barridos de vistas) y lista lo pendiente: verificación en navegador, CSP del admin, datos históricos de `reservas_espacios` y los literales JS y etiquetas fijas sin escape. También se actualizaron la fila del índice de ADR, la página de escape de salida y el inventario. Registro técnico: `docs/history/2026-12-10_cierre-nota-estado-adr-0042-y-rutas-documental--documentation.md`.
