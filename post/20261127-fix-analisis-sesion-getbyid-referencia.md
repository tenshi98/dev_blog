---
title: "Corregido el error al abrir la sesión de Análisis de texto"
tags:
  - asistenteIA
  - fix
---

# Corregido el error al abrir la sesión de Análisis de texto

## Resumen

El botón "Sesión" de Asistente IA - Análisis de texto fallaba con un error de paso por referencia. Ya funciona.

## Descripción

### Contexto

Al cargar la sesión se leía la configuración del modelo local llamando a `Base_GetByID` con un array literal.

### Porqué

`Base_GetByID` exige una variable (paso por referencia) y PHP 8 lo rechaza con un literal.

### Descripción

En `asistenteIAAnalisisSesion.php` el array se asigna primero a una variable y esa variable se pasa al método.

## Contenido del cambio

La sesión de Análisis de texto abre de nuevo con normalidad.

## Notas

Sin breaking changes ni acción requerida.
