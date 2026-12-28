---
title: "Búsqueda global de documentos"
tags:
  - sistema-gestion-documental
  - documental
  - busqueda
---

# Búsqueda global de documentos

## Resumen
Quien tenga el permiso especial «Documental - Búsqueda global» ya puede buscar documentos de toda la institución, no solo los propios.

## Descripción

### Contexto
La búsqueda personal solo muestra lo que el usuario puede ver por su perfil y flujo. Faltaba una búsqueda transversal para casos autorizados.

### Porqué
Hay funciones que necesitan localizar documentos fuera de su flujo habitual, sin abrir ese acceso a todos.

### Descripción
La pantalla Búsqueda global ofrece los mismos filtros (palabras o frase exacta, fechas, remitente, destinatario, categoría, área y tipo) y una tabla con carga incremental. Incluye los documentos enviados de cualquier persona, también los confidenciales; nunca los borradores ni los documentos en firma de otros. Sin el permiso, la búsqueda responde «sin permiso».

## Contenido del cambio
Controlador `documentalBusquedaGlobal`, 3 vistas y la suite `documentalBusquedaGlobalTesting` (222 casos, 0 fallos, por CLI). Detalle técnico en `docs/history/2026-12-15_sgd-task-070-documental-busqueda-global--developer.md`. No verificado en navegador.
