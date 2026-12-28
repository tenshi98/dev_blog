---
title: "El panel de Inverpas tiene perfil de usuario"
tags:
  - inverpas
  - panel
---

# El panel de Inverpas tiene perfil de usuario

## Resumen

Cada persona cambia su nombre, correo y clave en "Mi perfil". Todas las pantallas del panel están ahora bajo `/panel`.

## Descripción

### Contexto

Solo se podía cambiar la clave propia, y dos pantallas del panel tenían direcciones fuera de `/panel`.

### Porqué

Se buscaba un perfil completo y direcciones ordenadas.

### Descripción

Se creó el perfil, se movieron las direcciones y se cambió la foto de las noticias.

## Contenido del cambio

- "Mi perfil" en `/panel/perfil`, desde el nombre de usuario de la barra superior.
- Para cambiar el correo o la clave se pide la clave actual.
- La bienvenida está en `/panel/principal` y las páginas en `/panel/pagina`.
- Las noticias tienen su propia foto de encabezado.

## Notas

Las direcciones `/principal` y `/pagina` dejan de funcionar: hay que actualizar los marcadores guardados.
