---
title: "Librerías Office actualizadas a versiones estables"
tags:
  - vendors
  - seguridad
  - exportacion
---

# Librerías Office actualizadas a versiones estables

## Resumen

PhpSpreadsheet 5.11.0, PHPWord 1.4.0 y PHPPresentation 1.2.0 sustituyen a las copias sin etiqueta, con dependencias bloqueadas.

## Descripción

### Contexto

PhpSpreadsheet venía de `master` (sin versión) y las otras dos solo tenían el código fuente.

### Porqué

Poder acreditar qué versión corre en producción y recibir correcciones de seguridad (hallazgo H-05).

### Descripción

Se reinstalaron con Composer (sin paquetes dev), cada una con su `vendor/autoload.php` y `composer.lock`. La exportación a Excel sigue funcionando: la suite del helper pasa 103/103. Requisitos de PHP y extensiones en `docs/architecture/core/stack.md`.

## Contenido del cambio

Detalle técnico: `docs/history/2026-11-13_actualizar-libs-office-composer--developer.md`.
