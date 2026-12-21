---
title: "Instalada la librería PDF del core (TCPDF, FPDI y smalot/pdfparser)"
tags:
  - sistema-gestion-documental
  - pdf
  - vendors
---

# Instalada la librería PDF del core (TCPDF, FPDI y smalot/pdfparser)

## Resumen
El core ya tiene una librería PDF aislada y protegida, lista para el PDF institucional, la firma y la búsqueda del sistema de gestión documental.

## Descripción
Primera agrupadora de la Fase 2. En `vendors/libs/pdf/` se instalaron con Composer TCPDF (genera PDF), FPDI (importa y sella páginas) y smalot/pdfparser (extrae texto), solo producción y con versiones fijadas en `composer.lock`. La carpeta no es accesible por URL y no incluye los ejemplos de TCPDF. Se documentaron las licencias (LGPL-3.0 y MIT, uso por vinculación sin modificar) y se dejaron en un README la carga, la actualización y los límites (solo PDF con tabla xref clásica). Una prueba de humo (13 casos) genera un PDF, lo importa con FPDI y extrae su texto. Detalle técnico en `docs/history/2026-12-11_sgd-task-038-libreria-pdf--developer.md`.
