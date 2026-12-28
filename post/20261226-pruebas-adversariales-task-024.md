---
title: "Pruebas de ataque en la firma electrónica"
tags:
  - testing
  - seguridad
---

# Pruebas de ataque en la firma electrónica

## Descripción

### Contexto

Se amplían las pruebas de certificados, flujos de firma, firmas pendientes y la página pública de firma por enlace.

### Porqué

Comprobar que entradas hostiles y accesos a registros ajenos se rechazan.

### Detalle

De 1765 casos, 36 fallan por defectos. El principal: la comprobación de la identificación del firmante externo acepta coincidencias parciales con el certificado.

## Contenido del cambio

Solo se han ampliado las pruebas. No se ha modificado el código de la aplicación.
