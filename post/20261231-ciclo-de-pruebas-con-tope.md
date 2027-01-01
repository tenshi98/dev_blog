---
title: "Las pruebas siguen un orden fijo y tienen un límite"
tags:
  - pruebas
  - rendimiento
---

# Las pruebas siguen un orden fijo y tienen un límite

## Resumen

El sistema de pruebas cuenta cuántas veces se revisa cada módulo, repite solo lo que falló y se detiene al llegar a un límite.

## Descripción

### Contexto

Un módulo llegó a revisarse entero más de 70 veces en una misma tarea. Tras cada corrección se repetía todo, y nada indicaba cuándo parar.

### Porqué

Repetir pruebas que ya pasaban gasta tiempo y recursos. Hacía falta un orden claro y un final.

### Descripción

- Se prueba todo el módulo una vez y se corrigen los errores.
- Después se repiten solo las pruebas que fallaron.
- Cuando pasan, se prueba todo otra vez y el trabajo se da por cerrado.
- Cada módulo admite 3 revisiones completas y 5 rondas de corrección por petición. Al agotarse, el sistema no ejecuta nada más y se informa de lo que queda pendiente.
- Al final de cada ejecución se ve el contador y el paso siguiente.

## Contenido del cambio

- Herramienta de pruebas y normas de trabajo del equipo.
- La aplicación no cambia.

## Pendiente / Notas

- El límite solo se amplía con autorización expresa.
- La comprobación con errores introducidos a propósito, que era la más costosa, se hace solo cuando se pide.
