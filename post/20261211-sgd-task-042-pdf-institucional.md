---
title: "Los documentos ya se pueden generar como PDF institucional"
tags:
  - sistema-gestion-documental
  - pdf
  - documental
---

# Los documentos ya se pueden generar como PDF institucional

## Resumen
El módulo documental tiene un helper que arma el PDF del documento con la identidad de la institución, la vista previa con marca de agua y el guardado cifrado.

## Descripción
`InternalFunctionsDocumentalPdf` toma los márgenes, la tipografía, los colores y los logos de la configuración, escribe la cabecera del documento (número, fecha, asunto, De, Para y Con copia), el cuerpo saneado y el cuadro Elaborado/Revisado/Aprobado con el usuario activo. La marca de agua de la vista previa se superpone sobre una copia temporal, de modo que el archivo oficial no cambia. Al guardar, el PDF se cifra y queda como archivo y versión nuevos con su recorrido y auditoría. Las pruebas de maquetación y marca de agua pasan; las que usan la base de datos quedan por ejecutar cuando el módulo esté instalado. Detalle técnico en `docs/history/2026-12-11_sgd-task-042-pdf-institucional--developer.md`.
