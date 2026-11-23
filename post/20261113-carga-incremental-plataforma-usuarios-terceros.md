---
title: "Carga incremental en plataforma, usuarios, tokens, terceros y entidades"
tags:
  - root-plataforma
  - usuarios
  - tokens
  - terceros
  - entidades
  - carga-incremental
  - adr-0022
---

# Carga incremental en plataforma, usuarios, tokens, terceros y entidades

## Resumen

Las listas de estos módulos ya no pierden filas por encima de 2500: se cargan por bloques con "Cargar más / Cargar todo" y el Excel de uso anómalo de tokens llega al tope de exportación.

## Descripción

### Contexto

Cada lista leía como máximo `N_MaxItems` (2500) filas y el informe de uso anómalo de tokens truncaba su Excel a ese número. El mecanismo común (ADR-0022) y el piloto `entidadesListado` ya existían.

### Porqué

Evitar la pérdida silenciosa de datos sin romper el plugin de tablas del cliente (que pierde funciones si se añaden filas a mano).

### Descripción

Se migraron a bloques las listas de usuarios, bloqueos, categorías de permisos, crudNormal/crudResumen/crudInforme y observaciones (root_plataforma); usuarios y sus observaciones; tokens, clientes OAuth e informe de uso anómalo (con Excel por bloques); clientes de terceros con sus planes, usuarios y máquinas; y sectores, cargas, contactos, documentos y observaciones de entidades. Las filas viven ahora en parciales `*-UpdateListRows.php` y las tablas declaran `data-more-url`, `data-has-more` y `data-next-offset`. Las suites de pruebas se ajustaron a los nuevos conteos y estructura.

## Contenido del cambio

Las listas muestran el primer bloque y piden el resto bajo demanda; el filtro del servidor cubre toda la base. Las listas con agrupación por cabecera, sin plugin o con `GROUP BY` se dejaron como estaban y quedan reportadas.

## Notas

Sin breaking changes ni acción requerida. Las suites `sistemaTesteos` deben ejecutarse desde la web con sesión.
