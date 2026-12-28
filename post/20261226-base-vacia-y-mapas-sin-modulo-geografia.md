---
title: "Los mapas ya no rompen la página en instalaciones sin el módulo Geografía"
tags:
  - fix
  - mapas
---

# Los mapas ya no rompen la página en instalaciones sin el módulo Geografía

## Resumen

El listado de usuarios mostraba un error sobre la BASE del mapa. Ahora los mapas solo aparecen si el módulo Geografía está instalado, y la plataforma funciona instalada en la raíz del dominio.

## Descripción

### Contexto

En producción la plataforma se sirve desde la raíz del dominio y no tiene el módulo Geografía.

### Porqué

La ruta base vacía se consideraba un error y detenía la página. Además, los mapas se mostraban aunque el módulo no estuviera instalado.

### Descripción

Se aceptó la ruta base vacía en los mapas, el explorador de archivos y la vista previa de PDF. Los mapas de usuarios, contactos, solicitantes, ventas y los widgets del panel dependen ahora del módulo Geografía.

## Contenido del cambio

Sin el módulo, los formularios siguen permitiendo elegir ciudad y comuna en las listas desplegables.

## Notas

Quien use estos mapas debe tener instalado el módulo Geografía, que requiere los módulos de Entidades y Vehículos.
