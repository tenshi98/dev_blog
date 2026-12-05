---
title: "Asistente de correos: listado de credenciales por automatización"
tags:
  - asistenteCorreos
  - credenciales
---

# Asistente de correos: listado de credenciales por automatización

## Resumen

La ruta `asistenteCorreos/credenciales/listAll` ya no da "not found": muestra las automatizaciones con cuántas credenciales tiene cada una y permite abrirlas.

## Descripción

### Contexto
El permiso Credenciales solo tenía rutas por automatización y su entrada de menú apuntaba a una ruta inexistente.

### Porqué
Faltaba la pantalla de entrada del permiso.

### Descripción
Nuevo método `listAll`, nueva vista `asistenteCorreosCredenciales-List.php` y ruta registrada en el instalador.

## Contenido del cambio

Tabla de automatizaciones (activa, credenciales guardadas, estado SMTP); al elegir una se cargan sus tipos de credencial para editar, probar o borrar. Nunca se muestran valores guardados.

## Notas

Acción requerida: re-ejecutar el instalador del módulo para registrar la ruta nueva.
