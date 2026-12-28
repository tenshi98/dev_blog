---
title: "Protección de solicitudes y captcha del portal ciudadano"
tags:
  - sistema-gestion-documental
  - portal-ciudadano
  - seguridad
---

# Protección de solicitudes y captcha del portal ciudadano

## Resumen
El portal ciudadano ya puede proteger los datos y archivos que recibe y pedir un captcha de imagen en el registro.

## Descripción

### Contexto
El sitio público recibe datos personales y documentos; no debe poder leerlos después, y su registro está abierto a Internet.

### Porqué
Si alguien accediera al servidor del portal no podría leer lo guardado, y el captcha frena el registro automatizado sin depender de servicios externos.

### Descripción
Se agregó el componente que protege datos y archivos con la clave pública de la institución (solo el sistema interno puede abrirlos) y el captcha de imagen de un solo uso con vigencia de 5 minutos. Se copiaron al sitio la fuente del captcha y los scripts del campo de RUT. Incluye pruebas automáticas (78 casos, sin fallos).

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-084-portal-sellado--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
