---
title: "Librería de captura web para el Buscador"
tags:
  - searchindexer
  - web-scraping
  - composer
---

# Librería de captura web para el Buscador

## Resumen

Se instaló en `vendors/libs/webscraping` la librería con la que el buscador recorrerá y leerá las páginas: spatie/crawler 9.5.2, con Guzzle, symfony/dom-crawler y css-selector. Se documentaron sus versiones, requisitos y los nombres reales de su API.

## Descripción

### Contexto

El buscador interno captura por scraping las páginas que registra el administrador. La spec pide librerías especializadas vendorizadas con Composer, como ya se hace con PhpSpreadsheet.

### Porqué

La captura necesita una cola de URLs reanudable, un perfil de recorrido y un lector de HTML. Conocer la API exacta de la versión instalada evita implementar sobre supuestos.

### Descripción

- Carpeta nueva `vendors/libs/webscraping/` con `composer.json`, `composer.lock` y `vendor/` (sin paquetes de desarrollo).
- Requiere PHP 8.4 y las extensiones `curl`, `dom` y `mbstring`. Solo la carga el helper de captura; el sitio público no la usa.
- `docs/architecture/core/stack.md` recoge versiones, ruta de carga y la API verificada: cola, perfil y observer; opciones de Guzzle; tope de tamaño y espera entre peticiones; profundidad y URL de origen.
- Aviso: el tope de tamaño corta el cuerpo de la respuesta sin dar error.
