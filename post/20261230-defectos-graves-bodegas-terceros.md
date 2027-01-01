---
title: "Bodegas y Terceros: stock correcto y permisos en su sitio"
tags:
  - bodegas
  - terceros
  - seguridad
---

# Bodegas y Terceros: stock correcto y permisos en su sitio

## Resumen

Se corrigen cuatro defectos que dejaban datos incorrectos en Bodegas y Terceros. Además, los usuarios con bodegas asignadas ya solo ven y crean movimientos en ellas.

## Descripción

### Contexto

Las pruebas nuevas ejecutan la aplicación de verdad y encontraron errores que las anteriores no veían.

### Porqué

Tres de los defectos cambiaban datos sin avisar y el cuarto impedía editar racks. Uno de ellos permitía además manipular una consulta desde el formulario.

### Descripción

- **Borrar movimientos de bodega** devuelve el stock correcto aunque un producto aparezca en dos líneas o se trate de un traspaso.
- **Editar una zona** ya no la cambia de bodega, y **editar un rack** funciona en cualquier pasillo.
- **Máquinas visibles de un usuario de Terceros**: los cambios se guardan en el usuario que se está editando. Antes iban a otro.
- **Notificaciones de un usuario de Terceros**: el formulario ya no acepta usuarios de otra entidad ni valores manipulados.
- **Límite por bodegas**: con la opción activa, la lista de ingresos, egresos y traspasos solo muestra los movimientos de las bodegas asignadas. Crear uno en otra bodega se rechaza.

## Contenido del cambio

Si la opción de permisos por bodega está activa, conviene revisar que cada usuario tenga sus bodegas asignadas: sin ninguna, su lista de movimientos aparece vacía. El arreglo no corrige datos anteriores, así que hay que revisar el stock de productos con movimientos borrados y las máquinas asignadas a usuarios de Terceros.
