---
title: La integridad de los datos pasa a la aplicación
tags:
  - Base de datos
  - Instaladores
---

# La integridad de los datos pasa a la aplicación

## Resumen

Los módulos de gestión documental, firma electrónica, organización y portal ciudadano ya no crean claves foráneas en la base de datos. La aplicación se encarga de proteger las relaciones entre registros.

## Descripción

### Contexto

Cuatro instaladores declaraban claves foráneas, a diferencia del resto del sistema.

### Porqué

Para unificar el criterio en todo el sistema y eliminar esas restricciones también de la base de desarrollo.

### Descripción

Se quitaron las claves de los instaladores y de la base de desarrollo, conservando los índices. Los borrados que antes arrastraban registros relacionados ahora lo hacen desde la aplicación, y se añadió una protección al borrar usuarios.

## Contenido del cambio

- No se puede borrar un usuario con registros asociados: se muestra un aviso que sugiere inactivarlo.
- El resto del comportamiento se mantiene.

## Notas

Las instalaciones ya desplegadas conservan sus claves foráneas hasta que se limpien por separado.
