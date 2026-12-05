---
title: "Asistente Correos ya se puede instalar desde el backoffice"
tags:
  - Asistente Correos
  - Instalador
  - Seguridad
---

# Asistente Correos ya se puede instalar desde el backoffice

## Resumen

El módulo Asistente Correos tiene su instalador: crea sus 22 tablas, sus 10 permisos y sus rutas, y carga las 7 reglas base. Además queda fuera del MCP y de la matriz de tokens.

## Descripción

### Contexto

El módulo solo tenía su motor interno. Faltaba el paso que lo deja disponible en la plataforma.

### Porqué

Para poder asignar permisos, mostrar sus pantallas y guardar sus datos hace falta instalarlo. Sus tablas contienen credenciales y correos de terceros, así que no deben ser visibles para el MCP ni para la IA.

### Descripción

Se creó el instalador con tablas, índices, permisos (categoría 17), rutas y semilla de reglas, repetible sin perder datos ("Actualizar Modulo"). Se añadió el módulo a la lista de exclusiones de tokens y sus tablas a la lista negra del MCP.

## Contenido del cambio

Instalar, reinstalar y desinstalar se probaron en el entorno de desarrollo: sin duplicados, sin pisar reglas editadas y sin dejar restos al desinstalar. Una tabla auxiliar usa una clave propia en lugar de una compuesta porque el creador de tablas del núcleo no admite claves compuestas.

## Notas

Sin breaking changes ni acción requerida. Las pantallas llegarán en las siguientes tareas del proyecto.
