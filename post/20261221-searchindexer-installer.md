---
title: "Installer del módulo Buscador (searchIndexer)"
tags:
  - searchindexer
  - installer
  - sdd
---

# Installer del módulo Buscador (searchIndexer)

## Resumen

Se creó el instalador del módulo `searchIndexer`: crea las 9 tablas del buscador, sus índices (incluidos 6 FULLTEXT sobre el índice de búsqueda) y registra 5 permisos con 34 rutas bajo la categoría «Buscador».

## Descripción

### Contexto

Es la primera task (TASK-001) del proyecto del buscador interno con captura por web scraping. El esquema vive solo en el installer del módulo.

### Porqué

Sin las tablas, los permisos y las rutas no se puede construir ninguna otra pieza (helpers, CRUD, informe ni sitio).

### Descripción

- Archivo nuevo: `admin/app/modules/searchIndexer/installer/searchIndexerInstaller.php`.
- Tablas: dominios, páginas, cola, capturas, índice, sinónimos, términos de sinónimos, vocabulario y consultas. El texto capturado va en `utf8mb4`; URLs y hashes, en latin1.
- Permisos: Dominios, Páginas (con «Capturar ahora»), Índice (sin alta), Sinónimos e Informe de consultas.
- «Actualizar Módulo» se puede repetir sin duplicar permisos ni rutas y conserva los datos; «Desinstalar» borra tablas, permisos y rutas.
- Requiere el módulo de Crones instalado y la categoría de menú 18 creada antes de instalar.
- Se verificó por CLI en la BD de desarrollo, no desde el navegador.
