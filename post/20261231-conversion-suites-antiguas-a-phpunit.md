---
title: "Veinte suites antiguas pasan a PHPUnit"
tags:
  - pruebas
  - phpunit
---

# Veinte suites antiguas pasan a PHPUnit

## Resumen

Veinte suites `*Testing.php` de recursos humanos, reservas de servicios, plataforma, sistema y el portal de trabajadores pasan al formato PHPUnit. Aún no se han ejecutado.

## Descripción

### Contexto

El proyecto sustituye sus suites propias por PHPUnit (ADR-0060). Quedaban suites antiguas recién editadas, y las del portal de trabajadores no las ejecutaba el lanzador de pruebas.

### Porqué

Tener una sola forma de probar y que lo escrito se ejecute de verdad.

### Descripción

Cada caso antiguo se cubrió con una regla común, una prueba heredada o una nueva, o se descartó con motivo. Las pruebas del portal de trabajadores viven ahora en el módulo de recursos humanos. La tabla de correspondencia está en `docs/history/2026-12-31_conversion-suites-antiguas-a-phpunit--tester.md`.

## Contenido del cambio

Solo cambian pruebas. Se añade además la comprobación de las actualizaciones de base de datos 04, 06 y 07 de recursos humanos.

## Notas

Sin breaking changes. Queda pendiente ejecutar las suites.
