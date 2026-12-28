---
title: "Pruebas de ataque en configuración, documentos, adjuntos y descriptores"
tags:
  - testing
  - seguridad
---

# Pruebas de ataque en configuración, documentos, adjuntos y descriptores

## Descripción

### Contexto

Se amplían las pruebas de seis partes de la gestión documental.

### Porqué

Comprobar que datos hostiles en formularios, identificadores, filtros y permisos se rechazan sin exponer documentos ajenos.

### Detalle

De 4850 casos, 24 fallan por defectos de baja gravedad. El más visible: un texto con caracteres mal codificados provoca un error en lugar de un aviso.

## Contenido del cambio

Solo se han ampliado las pruebas. No se ha modificado el código de la aplicación.
