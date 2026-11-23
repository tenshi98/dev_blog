---
title: "Cierre de la expansión de funciones de vendors: 59 métodos y desviaciones abiertas"
tags:
  - functions
  - documentacion
---

# Cierre de la expansión de funciones de vendors: 59 métodos y desviaciones abiertas

## Resumen

Se cierra el proyecto `functions-vendors-expansion` con 59 métodos nuevos (cinco de los 64 previstos fueron descartados por decisión del usuario) y la validación documentada, con las desviaciones que siguen abiertas.

## Descripción

### Contexto

El proyecto añadía métodos a `vendors/application/functions/`. Los widgets se cerraron en `docs/history/20261113-widgets-common-graphics-views.md`; faltaban la validación global y el cierre documental.

### Porqué

El usuario decidió no implementar `validarTelefonoCL`, `distanciaRuta`, `passwordRehash`, `fuerzaPassword` y `getDeviceType`, y la documentación debía reflejar el código real.

### Descripción

Se ajustaron specs, requisitos, arquitectura y tasks al alcance de 59 métodos, se documentó el formato de datos de `table_v8` y se registró la evidencia: `php -l` 35/35 limpio, 59/59 métodos con PHPDoc completo, smoke CLI con 190 de 193 aserciones PASSED. Los 3 fallos corresponden a firmas distintas de la spec en `getLanguage`, `esBot` y `listarDirectorio`. Detalle en `docs/history/2026-11-13_functions-vendors-expansion-cierre--documentation.md`.

## Contenido del cambio

El proyecto queda con 15 de 15 tasks hechas. Quedan abiertas desviaciones documentadas (firmas, secciones numeradas, paleta de GR-4, filtro de esquema de imagen) y no se probaron los widgets en navegador.

## Notas

Sin breaking changes ni acción requerida: solo cambia documentación. Los stubs previos de widgets y gráficos cambiaron de contrato en el cambio anterior.
