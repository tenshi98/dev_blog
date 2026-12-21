---
title: "Gestión Documental: ajuste de rutas de los autorizados de listas"
tags:
  - Gestión Documental
  - Organización
---

# Gestión Documental: ajuste de rutas de los autorizados de listas

## Resumen
Se retiraron del instalador tres rutas de autorizados que no tenían función.

## Descripción

### Contexto
La pestaña Autorizados de las listas ya funcionaba, pero el instalador registraba además rutas de ver, consultar y editar un autorizado.

### Porqué
Un autorizado no se ve ni se edita: se quita y se vuelve a agregar, así que esas rutas no llevaban a ningún lado.

### Detalle
El módulo de organización registra ahora 35 rutas en lugar de 38. Quien ya lo tenga instalado debe usar «Actualizar Módulo» para limpiar las rutas retiradas. La funcionalidad de agregar y quitar autorizados no cambia.
