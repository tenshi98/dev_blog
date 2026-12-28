---
title: "Pruebas de ataque en el motor de firma electrónica"
tags:
  - testing
  - seguridad
---

# Pruebas de ataque en el motor de firma electrónica

## Descripción

### Contexto

Se amplían las pruebas de los componentes que manejan certificados, enlaces de firma, flujos y la firma de documentos PDF.

### Porqué

Comprobar que archivos y datos hostiles se rechazan sin dañar documentos ni bloquear el servidor.

### Detalle

De 626 casos, 15 fallan por defectos. Los principales: un certificado con un texto preparado hace que el documento firmado aparezca como alterado, y un PDF diminuto mal construido puede dejar la firma procesando hasta agotar el tiempo.

## Contenido del cambio

Solo se han ampliado las pruebas. No se ha modificado el código de la aplicación.
