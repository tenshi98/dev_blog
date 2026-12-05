---
title: "Cinco skills nuevas y busqueda por texto en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-1
---

# Cinco skills nuevas y busqueda por texto en el Asistente IA

## Resumen

El copiloto incorpora cinco skills (minuta, tareas, objeciones, soporte y tono) y el listado de conversaciones permite buscar por lo que se dijo en los turnos.

## Descripción

### Contexto

El copiloto traia cuatro skills base y el listado solo filtraba por titulo e idiomas.

### Porqué

Cubrir mas usos de la reunion (minutas, tareas, objeciones, soporte, tono) y encontrar una conversacion recordando una frase.

### Descripción

- Las skills nuevas se siembran al ejecutar «Actualizar Modulo»; no pisan las ediciones de las ya existentes.
- El filtro «Contiene el texto» busca dentro de los turnos de tus conversaciones (todas con nivel 4). Los signos `%`, `_` y `\` se buscan tal cual, el maximo es de 100 caracteres.
- Pendiente de validar con la base de datos y en pantalla (TASK-011.7 y TASK-014.4).

Detalle tecnico: `docs/history/2026-11-23_task-011-014-skills-semilla-filtro-texto--developer.md`.
