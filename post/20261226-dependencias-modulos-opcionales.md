---
title: "Configuración de plataforma sin módulos opcionales"
tags:
  - modularidad
  - fix
---

# Configuración de plataforma sin módulos opcionales

## Resumen

La configuración de la plataforma ya no falla cuando el Asistente IA no está instalado. Las opciones de bodegas y máquinas se ignoran si falta su módulo.

## Descripción

### Contexto

En una instalación sin `asistenteIA`, la pantalla de configuración mostraba un error fatal por una clase inexistente.

### Porqué

Las pantallas base deben funcionar con cualquier combinación de módulos opcionales.

### Descripción

Se comprueba la existencia de la clase en `sistemaOpciones.php` y `coreSistema.php`. En `UserRepository.php` las opciones ligadas a `bodegas` y `maquinas` quedan desactivadas si el módulo no está.

## Contenido del cambio

Instalar un subconjunto de módulos no rompe la configuración ni la ficha de usuarios.

## Notas

Subir los tres archivos. Los usuarios con sesión abierta deben volver a iniciarla.
