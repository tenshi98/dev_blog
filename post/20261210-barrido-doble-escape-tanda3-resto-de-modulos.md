---
title: "Corregido el doble escape de textos en las vistas de documental, organización, campañas, cron y otros módulos"
tags:
  - frontend
  - fix
  - documental
  - organizacion
  - campanas
  - cron
---

# Corregido el doble escape de textos en las vistas de documental, organización, campañas, cron y otros módulos

## Resumen
Los textos con `<`, `"` o `&` en los módulos documental, organización, campañas, cron, plataforma, bodegas, geografía, sistema, principal, entidades y vehículos ya no se muestran con entidades visibles (`&lt;b&gt;`).

## Descripción

### Contexto
El framework escapa todo lo que llega a la vista y estas pantallas lo volvían a escapar, así que un asunto, un nombre o un título con esos caracteres salía deformado en listados, fichas y resúmenes.

### Porqué
Tercera y última tanda del barrido decidido en `docs/architecture/ui/output-escaping.md`: escapar una sola vez sin perder la protección contra XSS.

### Descripción
70 vistas pasan a escapar los datos que vienen del framework sin recodificar entidades ya presentes. Se dejaron sin cambio los datos que la propia vista construye (URLs, números, fechas, constantes) y los casos de origen mixto. En documental, el cuerpo de documentos, versiones y plantillas dentro del recuadro aislado ahora se ve como documento y no como código. Se comprobó con renderizados reales antes y después y con 94 suites de los módulos, que quedaron igual que antes del cambio. Se reprodujo con una vista real que el historial de reservas de espacios no escapa el texto del evento (no corregido, pendiente de decisión).

## Contenido del cambio
Vistas de `documental`, `organizacion`, `campanas`, `cron`, `root_plataforma`, `bodegas`, `geografia`, `sistema`, `main`, `entidades` y `vehiculos`.

## Notas
Siguen con doble escape los campos que pasan por `Fnc_FormInputs` (decisión pendiente) y dos casos de origen mixto (mensaje de ejecuciones de cron y pantalla de pruebas). El historial de `reservas_espacios` queda como posible XSS almacenado a decidir. Ver el registro técnico `2026-12-10_barrido-doble-escape-tanda3-resto-de-modulos--developer.md`.
