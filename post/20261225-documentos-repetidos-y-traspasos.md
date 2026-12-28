---
title: "Documentos repetidos y traspasos entre bodegas"
tags:
  - facturacion
  - bodegas
---

# Documentos repetidos y traspasos entre bodegas

## Resumen

Se muestra el aviso correcto al repetir un documento y un traspaso ya no admite productos en un solo lado.

## Descripción

### Contexto

Al repetir un número de documento con otro relacionado aparecía un error genérico. En un traspaso se podía agregar un producto solo como ingreso o egreso.

### Porqué

Para informar la causa del rechazo y mantener el stock coherente.

### Descripción

- El documento repetido se rechaza indicando que ya existe.
- En un traspaso, los productos se agregan únicamente como traspaso.

## Contenido del cambio

Dos validaciones en facturación y bodegas.

## Notas

Los ingresos y egresos normales no cambian.
