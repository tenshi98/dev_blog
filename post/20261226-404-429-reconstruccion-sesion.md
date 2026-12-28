---
title: "Errores 404 y 429 tras iniciar sesión"
tags:
  - sesion
  - correccion
---

# Errores 404 y 429 tras iniciar sesión

## Resumen

El panel podía dejar sus widgets con errores 404 y bloquear al usuario con "Demasiadas solicitudes". Se corrigió la forma de reconstruir la sesión.

## Descripción

### Contexto

En el hosting aparecían ráfagas de 404 y 429 justo después de entrar.

### Porqué

Al reconstruir la sesión se cambiaba el token, y las peticiones que iban en paralelo quedaban fuera.

### Descripción

El token se cambia solo al iniciar sesión. Una petición AJAX sin sesión responde 401 y la pantalla vuelve al login. Los rechazos quedan anotados en el log con su motivo. Detalle en `docs/history/2026-12-26_404-429-reconstruccion-sesion--debugger.md`.

## Contenido del cambio

Los paneles con varios widgets cargan sin perder la sesión entre sí.

## Notas

Hay que subir los archivos cambiados al hosting. Probado solo en local.
