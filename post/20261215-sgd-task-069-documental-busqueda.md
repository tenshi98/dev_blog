---
title: "Búsqueda personal de documentos"
tags:
  - sistema-gestion-documental
  - documental
  - busqueda
---

# Búsqueda personal de documentos

## Resumen
Ya se puede buscar documentos por contenido y filtros, viendo solo lo que el usuario tiene permitido, incluidos sus borradores.

## Descripción

### Contexto
El módulo documental tenía el índice de búsqueda y las reglas de acceso, pero ninguna pantalla para usarlos.

### Porqué
Los usuarios necesitan encontrar rápido documentos propios sin ver los ajenos ni los confidenciales a los que no tienen acceso.

### Descripción
La pantalla Búsqueda permite buscar por palabras o frase exacta entre comillas y filtrar por rango de fechas, remitente, destinatario, categoría, área de origen y tipo. Los resultados se muestran en una tabla con carga incremental, del más relevante al más reciente. Solo aparecen los documentos que el usuario puede ver; sus borradores propios sí, los ajenos no.

## Contenido del cambio
Controlador `documentalBusqueda`, 3 vistas y la suite `documentalBusquedaTesting` (202 casos, 0 fallos, ejecutada por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-069-documental-busqueda--developer.md`. No verificado en navegador.
