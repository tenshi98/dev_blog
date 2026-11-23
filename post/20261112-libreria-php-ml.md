---
title: "Librería php-ml incorporada"
tags:
  - librerias
  - machine-learning
---

# Librería php-ml incorporada

## Resumen

Se añadió php-ml 0.10.0 en `vendors/libs/php-ml` con su propio autoloader.

## Descripción

### Contexto

No había librería de machine learning disponible.

### Porqué

Permitir clasificación, regresión y clustering (por ejemplo, detección de fraudes) desde PHP.

### Descripción

Se copió el código fuente de la librería y se creó `autoload.php` (PSR-4, sin Composer).

## Contenido del cambio

Uso: `require_once 'vendors/libs/php-ml/autoload.php';` y namespace `Phpml\`.

## Notas

SVC/SVR no funcionan (no se incluyen los binarios libsvm). Sin breaking changes.
