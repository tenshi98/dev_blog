---
title: "Ya se puede firmar y verificar PDF con certificado propio"
tags:
  - sistema-gestion-documental
  - firma-electronica
  - pdf
---

# Ya se puede firmar y verificar PDF con certificado propio

## Resumen
La plataforma cuenta con el componente que firma un PDF con el certificado `.p12` de la persona y que comprueba las firmas de un documento.

## Descripción
Se firma sin reescribir el documento original, se pueden añadir varias firmas sucesivas y cada una conserva su validez. Al verificar se informa el firmante, la entidad certificadora, la fecha, si la firma está íntegra y si hubo cambios posteriores a la última firma. Documentos cifrados o con formato de referencias comprimido se rechazan con un mensaje claro. La clave del certificado solo se usa en memoria. Detalle en `docs/history/2026-12-11_sgd-task-041-functions-pdf-sign--developer.md`.
