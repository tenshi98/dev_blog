---
title: "Captura web del Buscador"
tags:
  - searchindexer
  - captura
  - seguridad
  - testing
---

# Captura web del Buscador

## Resumen

Se creó `FunctionsSearchIndexerCaptura` y sus tres piezas auxiliares: el componente que recorre las páginas semilla del buscador, extrae su contenido y lo guarda en el índice. Incluye su suite de pruebas.

## Descripción

### Contexto

El buscador interno necesita alimentarse de páginas de sitios propios o autorizados. Hasta ahora solo existían las tablas, la librería de scraping, el tratamiento de texto y el indexador.

### Porqué

La captura debe ser segura (solo dominios autorizados y nunca redes internas ni servicios de metadatos), reanudable y acotada en tiempo, para poder lanzarla desde un botón o desde el cron sin colgar el servidor.

### Descripción

- Solo se capturan direcciones `http` o `https` sin usuario ni contraseña, de un dominio activo de la lista blanca; las redes privadas solo se admiten si el dominio lo permite y los rangos reservados se rechazan siempre.
- Cada enlace, cada petición y cada redirección se vuelven a validar, y la conexión se fija a las direcciones IP validadas para que un DNS malicioso no pueda desviarla.
- Si falla el registro de la captura, la página semilla recupera el estado que tenía y no pierde una captura parcial en curso.
- Una captura trabaja hasta un tope de páginas y de segundos; si quedan páginas, queda «parcial» y continúa en la siguiente ejecución sin descargar de nuevo lo ya procesado.
- Dos capturas de la misma semilla no se pisan: la segunda recibe «ya se está capturando».
- Una página que responde 404 o 410 se elimina del índice; recapturar sin cambios no reescribe los textos.
- Cada captura deja una fila en la bitácora con sus contadores y un mensaje legible.
- Si el sitio responde «demasiadas solicitudes» (429), esas páginas cuentan como fallidas.
- La suite (226 casos) corre en transacciones que se revierten y no deja datos de prueba.
