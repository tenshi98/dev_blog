---
title: "MCP: excepciones de PII por columna, Direccion_img oculta y cache endurecida"
tags:
  - mcp
  - seguridad
  - sdd
---

# MCP: excepciones de PII por columna, Direccion_img oculta y cache endurecida

## Resumen

El MCP muestra mas datos de contacto por decision del usuario, oculta siempre `Direccion_img` y revalida mejor su cache.

## Descripcion

### Contexto

El MCP da acceso por modulo (ADR-0015) y oculta por defecto los datos personales, con excepciones por tabla completa.

### Porque

Tras verificar el catalogo real, el usuario pidio mostrar los datos de contacto de `entidades_listado_contactos` y `solicitantes_listado_contactos`, las coordenadas de `vehiculos_listado` y `FNacimiento` de `entidades_listado_cargas`, ocultar siempre `Direccion_img` y endurecer la lectura de la cache del catalogo.

### Detalle

- `PII_EXEMPT` admite excepciones por tabla o por columna.
- Nueva lista `HIDDEN_COLUMNS` con `Direccion_img`, oculta en todas las tablas.
- `loadCache` comprobara que cada tabla pertenece al installer de su modulo, que los permisos son un subconjunto de los controladores reales y reaplicara el manifiesto.
- Nuevo ADR-0016, decisiones D-32 y D-33 y ocho tasks nuevas en `projects/mcp-servidor`. Aun no hay codigo: lo implementara el developer.
