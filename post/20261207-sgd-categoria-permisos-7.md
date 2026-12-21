---
title: "Gestión Documental: los permisos usan la categoría 7 «Gestión Documentación»"
tags:
  - Gestión Documental
  - Permisos
---

# Gestión Documental: los permisos usan la categoría 7 «Gestión Documentación»

## Resumen
Los installers de organizacion, documental, firmaElectronica y ciudadanos colgarán sus permisos de la categoría 7, que ya existe en la base de datos, en vez de una categoría 18 nueva.

## Descripción

### Contexto
El plan sembraba una categoría 18 «Gestión Documental» desde el installer de organizacion.

### Porqué
El usuario pidió usar la categoría existente 7 «Gestión Documentación».

### Descripción
Las rutas del módulo pasaron a `gestionDocumentacion/...` porque el menú exige que coincidan con la carpeta de la categoría. Se retiró la tarea que creaba la categoría 18 y las tareas de permisos pasaron a la 7. La verificación previa ahora comprueba que la 7 existe.

## Contenido del cambio
Plan más simple: ningún installer crea la categoría.

## Notas
Sin breaking changes: aún no hay código de estos módulos. En una instalación nueva la fila 7 debe existir antes de instalar los módulos.
