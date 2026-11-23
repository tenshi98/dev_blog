---
title: "Correcciones de la verificación de geografía de Chile"
tags:
  - geografia
  - entidades
  - informes
---

# Correcciones de la verificación de geografía de Chile

## Resumen

Se corrigieron los hallazgos de la revisión de las fichas de entidad, los formularios con comuna y el informe de ventas por región. Falta ejecutar las suites y las pruebas manuales en el navegador.

## Descripción

### Contexto

La revisión estática dejó cuatro problemas que impedían dar por terminada la integración del mapa y la comuna.

### Porqué

Cada uno contradecía la especificación o rompía un flujo que ya funcionaba.

### Detalle

- La ficha de la entidad ahora siempre indica en qué comuna cae la coordenada y avisa cuando no coincide con la comuna registrada.
- Contactos y solicitantes ya no rechazan guardar una región sin comuna: la verificación solo corre si se informan ambas, igual que en usuarios.
- El informe de ventas responde error 400 si la región no es un número entre 1 y 15.
- Se ajustaron dos conteos de la suite de entidades que no reflejaban la vista parcial de listas añadida antes.
- Mediciones: la búsqueda de comuna por coordenadas tarda 41 ms la primera vez y 0,04 ms después; `install.sql` no cambió.

Registro técnico: `docs/history/2026-11-18_geografia-chile-cierre-verificaciones--developer.md`.
