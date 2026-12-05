---
title: "Asistente Correos: la categoría de permisos ya existe en la base de datos"
tags:
  - Asistente Correos
  - Permisos
---

# Asistente Correos: la categoría de permisos ya existe en la base de datos

## Resumen
Se comprobó que la categoría de permisos "Asistente Correos" ya está en la base de datos con los datos pedidos, por lo que el instalador del módulo ya no la crea.

## Descripción

### Contexto
El plan incluía crear la categoría al instalar.

### Porqué
Ya existe y coincide exactamente; el usuario prefirió que viniera de la base de datos.

### Descripción
Se eliminó la tarea que la creaba y se anotó el riesgo: en una instalación nueva hay que crearla a mano antes de actualizar el módulo.

## Contenido del cambio
Plan más simple y sin duplicidades.

## Notas
Sin breaking changes: aún no hay código.
