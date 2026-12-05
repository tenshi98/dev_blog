---
title: "Asistente de correos: suite de pruebas de Equivalencias"
tags:
  - asistente-correos
  - testing
---

# Asistente de correos: suite de pruebas de Equivalencias

## Resumen

Nueva suite `asistenteCorreosEquivalenciasTesting` (712 casos, 0 fallos) para el controller de Equivalencias, sus 6 vistas y los botones Filtrar / Importar semilla. TASK-012.18 queda hecha.

## Descripción

### Contexto

Equivalencias (TASK-012.1 a 012.17) no tenía pruebas.

### Porqué

Cubrir ids cifrados, anti IDOR (V-19), la unicidad de equivalencias activas bajo el bloqueo de la automatización, la importación idempotente de la semilla (86 la primera vez, 0 la segunda), los filtros con comodines literales, la carga incremental y la auditoría sin datos del cliente, de forma que una regresión se detecte.

### Descripción

La suite se ejecutó por CLI junto a las otras 17 del módulo (4580 casos, 0 fallos) y se validó con 224 mutaciones del código productivo, todas detectadas tras cerrar 10 huecos en `testing/`. Los bloqueos se comprueban contra una segunda conexión real y la paginación con 2501 filas. No se encontraron defectos en el controller ni en las vistas.

## Contenido del cambio

Solo `admin/app/modules/asistenteCorreos/testing/asistenteCorreosEquivalenciasTesting.php` y la hoja TASK-012.18.

## Notas

Sin breaking changes. Pendientes: recorrido manual en navegador (incluido «Importar semilla» y «Cargar más») y los selects Sí/No que conservan la opción de marcador del helper (neutralizada por obligatoriedad y preselección).
