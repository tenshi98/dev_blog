---
title: "Indexador del Buscador"
tags:
  - searchindexer
  - indexacion
  - testing
---

# Indexador del Buscador

## Resumen

Se creó `FunctionsSearchIndexerIndexador`, el componente que guarda las páginas en el índice de búsqueda y mantiene el vocabulario del buscador. Incluye su suite de pruebas.

## Descripción

### Contexto

El buscador interno captura páginas y las muestra por relevancia. Entre la captura y la búsqueda hace falta una pieza que guarde cada página, detecte si cambió y mantenga la lista de términos conocidos.

### Porqué

Centralizar la escritura del índice garantiza que cada página se guarde igual venga de la captura, del administrador o de otro módulo, y que el vocabulario de «¿Quiso decir?» nunca se desalinee de lo indexado.

### Descripción

- Guarda una página por su URL: la crea, la actualiza si su contenido cambió, solo refresca la fecha si no cambió, o la descarta si otra URL de la misma semilla ya tiene el mismo contenido.
- Al actualizar conserva lo que decidió el administrador: visibilidad, ajuste de puntaje, etiquetas y estado.
- Borra una fila, una URL o todas las filas de una semilla y descuenta sus términos del vocabulario.
- Permite excluir una fila de las búsquedas y copiar a todas las filas de una semilla los datos heredados que se editaron en ella.
- Los emoji de los textos se reemplazan por un espacio, porque la conexión a la base de datos de la plataforma no admite caracteres de 4 bytes.
- La suite (298 casos) corre dentro de transacciones que se revierten y no deja datos de prueba.
