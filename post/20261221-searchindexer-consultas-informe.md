---
title: "Consultas del Buscador: informe de lo que se busca y purga automática"
tags:
  - searchindexer
  - consultas
  - cron
---

# Consultas del Buscador: informe de lo que se busca y purga automática

## Resumen

Se creó la pantalla «Consultas del buscador», que muestra qué se busca en el sitio y en la administración, y una tarea automática que borra las consultas de más de un año.

## Descripción

### Contexto

El buscador guardaba cada búsqueda, pero no había forma de verlas ni de limitar cuánto tiempo se conservan.

### Porqué

Saber qué buscan las personas y qué no encuentran permite mejorar el contenido y los sinónimos. Guardar las búsquedas para siempre no es necesario y hace crecer la base.

### Descripción

- Se elige un período (por defecto los últimos 30 días, hasta un máximo de 366), el origen (sitio web o administración), un texto a buscar y, si se quiere, solo las búsquedas sin resultados.
- Arriba se ven los totales del período: cantidad de búsquedas, porcentaje sin resultados y tiempo promedio.
- La vista «Términos» agrupa las búsquedas iguales (`Camión` y `camion` cuentan juntas) y muestra cuántas veces se buscó, cuántas sin resultados, el promedio de resultados, el tiempo, los clics y la última vez. La vista «Detalle» lista cada búsqueda, la más reciente primero.
- Lo que escribió la persona se muestra como texto, nunca como código.
- La pantalla avisa que las consultas se conservan 365 días.
- La tarea «Buscador - Purgar consultas antiguas» corre cada día a las 03:30 y borra las consultas con más de 365 días. Se crea inactiva: un administrador debe activarla en la sección de tareas programadas.
