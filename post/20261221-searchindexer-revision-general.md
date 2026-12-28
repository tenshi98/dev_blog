---
title: "Buscador: revisión general de pruebas"
tags:
  - searchindexer
  - pruebas
---

# Buscador: revisión general de pruebas

## Resumen

Se ejecutaron todas las pruebas del buscador juntas. Casi todo funciona, pero el proyecto aún no puede darse por cerrado: faltan las pruebas que necesitan la cuenta de base de datos restringida del sitio público.

## Descripción

### Contexto

El buscador tiene una parte de administración y un sitio público. Antes de cerrar el proyecto había que probar todo en conjunto.

### Porqué

Detectar fallos entre piezas que las pruebas parciales no habrían visto.

### Descripción

- De 2 560 comprobaciones, 2 555 pasaron. Las 5 que fallan son la misma (la prueba pide un usuario con sesión iniciada y la ejecución desde consola no la tiene); no son un defecto del buscador.
- Instalar, actualizar y desinstalar el módulo funciona y no pierde datos; el módulo quedó instalado y vacío, como estaba.
- El sitio público responde con un error genérico cuando no puede conectarse a la base de datos, sin mostrar detalles.
- Falta verificar todo lo que usa la cuenta restringida del sitio (búsquedas reales, sugerencias, redirección de clics y permisos de esa cuenta), el rastreo real de páginas, y las pruebas con mucho volumen. Se harán cuando se cree esa cuenta.
- Se detectó que la hora de la base de datos (UTC) y la de PHP (Santiago) difieren en 3 horas; el buscador usa la hora de la base.
