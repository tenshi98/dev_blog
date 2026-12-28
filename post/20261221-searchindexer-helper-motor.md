---
title: "Motor de búsqueda del Buscador"
tags:
  - searchindexer
  - busqueda
  - testing
---

# Motor de búsqueda del Buscador

## Resumen

Se creó `FunctionsSearchIndexerMotor`, el componente que consulta el índice del buscador, ordena por relevancia, filtra, pagina, sugiere y registra las consultas. Incluye su suite de pruebas.

## Descripción

### Contexto

El índice ya se llenaba con las páginas capturadas, pero no había forma de consultarlo.

### Porqué

La web pública y el administrador deben buscar con las mismas reglas de relevancia y visibilidad, sin repetir consultas en cada vista.

### Descripción

- Busca por texto con ordenación por relevancia (el título pesa más que el contenido), con ajustes por página reciente, popular y peso de la semilla.
- Si no hay coincidencias exactas prueba coincidencias parciales y sugiere la corrección de un término mal escrito.
- La web solo muestra contenido público y activo; el administrador ve todo y puede filtrar más.
- Ofrece sugerencias al escribir, páginas similares, lo más reciente, filtros disponibles, registro de consultas y clics, y purga de consultas de más de un año.
