---
title: "Plantillas de expediente: crear, editar y gestionar desde la ficha"
tags:
  - sistema-gestion-documental
  - documental
  - expedientes
  - plantillas
---

# Plantillas de expediente: crear, editar y gestionar desde la ficha

## Resumen
La pestaña Plantillas de la ficha del expediente ya funciona: lista las plantillas aplicables y permite crearlas, verlas, editarlas y borrarlas.

## Descripción

### Contexto
Los expedientes se pueden crear a partir de una plantilla, pero no había forma de administrar esas plantillas y la pestaña de la ficha quedaba vacía.

### Porqué
Hay que poder definir plantillas reutilizables (con su serie y su estructura de secciones y descriptores obligatorios) para gestionar expedientes de forma homogénea.

### Descripción
Desde la ficha de un expediente, la pestaña Plantillas muestra las plantillas de la serie del expediente y las que no tienen serie. Con permiso de edición se puede crear una plantilla (nombre único, serie opcional y estructura opcional en JSON), editarla, inactivarla o borrarla. Una plantilla que ya usa algún expediente no se borra: se inactiva.

## Contenido del cambio
Controlador `documentalExpedientesPlantillas`, 6 vistas y la suite `documentalExpedientesPlantillasTesting` (208 casos, 0 fallos, ejecutada por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-068-documental-expedientes-plantillas--developer.md`. No verificado en navegador.
