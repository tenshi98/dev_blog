---
title: "El panel de Inverpas suma bienvenida, usuarios y recuperación de acceso"
tags:
  - inverpas
  - usuarios
---

# El panel de Inverpas suma bienvenida, usuarios y recuperación de acceso

## Resumen

Al ingresar se ve una página de inicio con accesos a cada sección. Las cuentas se administran desde el panel y hay una forma segura de recuperar el acceso.

## Descripción

### Contexto

El ingreso llevaba directo al listado de páginas y las cuentas se creaban por línea de comandos.

### Porqué

Se necesitaba dar acceso a más personas y no depender del servidor si se elimina la cuenta principal.

### Descripción

Se añadieron tres pantallas y se ordenaron las direcciones del panel.

## Contenido del cambio

- Bienvenida en `/principal` y páginas en `/pagina`.
- Mantenedor de usuarios: crear, editar, desactivar y eliminar.
- Recuperación de la cuenta principal con una llave secreta, solo si no existe.

## Notas

Las direcciones `/panel/paginas/...` cambiaron a `/pagina/...`. En producción hay que definir una llave de recuperación propia o dejarla vacía.
