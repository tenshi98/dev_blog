---
title: "Recursos Humanos: primer paso del módulo, su instalador"
tags:
  - recursos-humanos
  - instalador
---

# Recursos Humanos: primer paso del módulo, su instalador

## Resumen

Comienza el módulo de Recursos Humanos. Su instalador crea las tablas, carga los catálogos y registra los permisos.

## Descripción

### Contexto

El módulo estaba especificado, sin código.

### Porqué

Todo lo demás (fichas, préstamos, bonificaciones y portal) necesita estas tablas y permisos.

### Descripción

Se creó `recursosHumanosInstaller` con 35 tablas, catálogos iniciales y 18 permisos. Sus datos quedan fuera del MCP y de las consultas por IA. Se probó instalar, reinstalar y desinstalar en una base temporal.

## Contenido del cambio

El instalador se puede repetir sin duplicar datos ni pisar catálogos editados. Las pantallas llegan en las siguientes entregas.

## Notas

Sin breaking changes. Conviene esperar a las pantallas antes de instalarlo en un entorno de uso.
