---
title: "Generar, previsualizar y exportar el PDF de un documento"
tags:
  - sistema-gestion-documental
  - pdf
  - documental
---

# Generar, previsualizar y exportar el PDF de un documento

## Resumen
El módulo documental tiene un controlador para generar el PDF institucional, verlo con marca de agua, descargar el PDF oficial y exportar el recorrido.

## Descripción
`documentalDocumentosPdf` genera y guarda el PDF cifrado de un documento en elaboración, muestra una vista previa con marca de agua del usuario sin guardarla, entrega el PDF oficial tal como se guardó (verificando su huella antes de enviarlo) y exporta el recorrido a PDF con el mismo control de cuota que la exportación a Excel. Todos exigen acceso al documento y responden igual si no existe o no se puede ver. Las pruebas de estructura, rutas y fuente pasan; las que usan la base de datos quedan por ejecutar con el módulo instalado. Detalle en `docs/history/2026-12-11_sgd-task-044-documentos-pdf--developer.md`.
