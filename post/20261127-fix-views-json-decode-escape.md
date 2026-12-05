---
title: "Corregida la lectura de datos JSON en varias vistas"
tags:
  - vistas
  - fix
---

# Corregida la lectura de datos JSON en varias vistas

## Resumen
Seis pantallas leían mal los datos JSON guardados y los mostraban vacíos; ya los leen bien.

## Descripción

### Contexto
El framework escapa las comillas al pasar los datos a las vistas.

### Porqué
Eso impedía interpretar el JSON de métricas, entidades y redirecciones.

### Descripción
Se decodifican las entidades HTML antes de leer el JSON en las seis vistas.

## Contenido del cambio
Métricas de informes (Reposición, Segmentación, Riesgo de cancelación, Uso anómalo), entidades de Conversaciones y redirecciones de Clientes OAuth.

## Notas
Sin breaking changes ni acción requerida.
