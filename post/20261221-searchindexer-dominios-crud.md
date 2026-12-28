---
title: "Pantalla de dominios permitidos del Buscador"
tags:
  - searchindexer
  - dominios
  - crud
---

# Pantalla de dominios permitidos del Buscador

## Resumen

Se creó la pantalla para administrar la lista de dominios que el buscador puede capturar: listado con filtros, ver, crear, editar y borrar.

## Descripción

### Contexto

El buscador solo captura sitios de una lista blanca de dominios, pero esa lista no se podía administrar desde el sistema.

### Porqué

Sin esta pantalla había que editar la base de datos a mano para autorizar un sitio, lo que es lento y propenso a errores.

### Descripción

- Cada dominio muestra si incluye subdominios, si permite direcciones internas, su estado y cuántas páginas semilla tiene.
- Al guardar, el dominio se limpia solo: `HTTPS://Ejemplo.CL/ruta` queda `ejemplo.cl`. No se aceptan nombres sin punto, salvo `localhost` o una dirección IP.
- No se puede repetir un dominio ni borrar uno que tenga páginas semilla.
- La opción de permitir direcciones internas lleva una advertencia: solo debe usarse en sitios propios.
