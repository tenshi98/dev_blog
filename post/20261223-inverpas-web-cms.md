---
title: "La web de Inverpas se edita desde su propio panel"
tags:
  - sitios
  - inverpas
  - contenido
---

# La web de Inverpas se edita desde su propio panel

## Resumen

El contenido de la web de Inverpas pasó del código a una base de datos y se edita en un panel con acceso por clave. El sitio se ve igual que antes.

## Descripción

### Contexto

Cambiar un texto o una imagen exigía editar archivos PHP repartidos en tres lugares.

### Porqué

Se necesitaba editar cada página por separado sin tocar código y sin perder el diseño.

### Descripción

Cada página es una lista de bloques que conservan los estilos actuales. El contenido existente se cargó en la base como punto de partida.

## Contenido del cambio

- Edición por página, con borrador, vista previa, publicación e historial.
- Páginas nuevas, menús ordenables y biblioteca de imágenes.
- Título, descripción e imagen para buscadores y redes en cada página.
- Teléfonos, correos, redes y logo editables en Ajustes.

## Notas

Acción requerida: el sitio ahora necesita MySQL. Antes de publicar en producción hay que crear la base y ejecutar el instalador (`sites_inverpas_web/README.md`).
