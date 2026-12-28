---
title: "Helper de texto del Buscador"
tags:
  - searchindexer
  - busqueda
  - testing
---

# Helper de texto del Buscador

## Resumen

Se creó `FunctionsSearchIndexerTexto`, la pieza que prepara el texto del buscador: normaliza, interpreta lo que escribe el usuario, arma las expresiones de búsqueda, resalta coincidencias, resume, sugiere correcciones y normaliza URLs. Incluye su suite de pruebas.

## Descripción

### Contexto

El buscador interno necesita entender consultas como `camión "tolva roja" -usado` y mostrar resultados con las coincidencias marcadas. Ese trabajo con texto lo comparten el indexador, la captura, el motor de búsqueda y el sitio público.

### Porqué

Centralizarlo evita duplicar reglas delicadas (seguridad del HTML, sintaxis de `MATCH ... AGAINST`, acentos) y permite probarlas una sola vez.

### Descripción

- Interpreta la consulta: términos, frases entre comillas, exclusiones con `-` y palabras cortas; máximo 10 elementos y 200 caracteres.
- Amplía los términos con sinónimos activos y arma la expresión booleana (`+(camion* camiones* truck*) +"tolva roja" -usado*`) sin caracteres que puedan romperla.
- Resalta con `<mark>` sin distinguir acentos ni mayúsculas, con el texto siempre escapado y como máximo 20 marcas; el resumen se centra en la primera coincidencia.
- «¿Quiso decir?» compara con el vocabulario por distancia de edición (1 para palabras de hasta 4 letras, 2 para las demás).
- Normaliza URLs (esquema, host, puerto, fragmento, parámetros `utm_*`) y calcula su hash.
- Suite con 228 casos, sin escrituras en la base de datos.
