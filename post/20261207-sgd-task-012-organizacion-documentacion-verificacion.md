---
title: "Gestión Documental: documentación y verificación del módulo Organización"
tags:
  - Gestión Documental
  - Organización
  - Documentación
---

# Gestión Documental: documentación y verificación del módulo Organización

## Resumen
El módulo Organización (áreas, listas de distribución y política de remisión) ya tiene su documentación y su instalación quedó comprobada.

## Descripción

### Contexto
El módulo estaba construido, pero no tenía una guía propia ni figuraba en el inventario de módulos del sistema.

### Porqué
Para que cualquiera pueda entender qué hace, qué permisos necesita y cómo se instala o actualiza sin leer todo el código.

### Detalle
Se escribió el README del módulo, que explica sus cinco tablas, los dos permisos de la categoría «Gestión Documentación» con sus 35 rutas, las reglas de la política de remisión (misma área, área y subáreas, o cualquier área), el funcionamiento de las listas, sus miembros y autorizados, y los tres helpers compartidos. El inventario de módulos incorpora la fila de Organización y su dependencia de Usuarios. Quien ya tuviera el módulo instalado debe usar «Actualizar Modulo» para recibir los cambios de rutas, y si la columna de siglas existía con 10 caracteres hay que reinstalar o ajustarla a mano. La instalación se repitió dos veces sin duplicados, las ocho suites de pruebas del módulo pasaron y la base de desarrollo quedó como estaba. Todavía no se probó en un navegador ni se asignaron permisos a un usuario demo.
