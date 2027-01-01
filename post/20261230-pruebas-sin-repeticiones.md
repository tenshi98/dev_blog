---
title: "Las pruebas ya no se repiten sin motivo"
tags:
  - pruebas
  - rendimiento
---

# Las pruebas ya no se repiten sin motivo

## Resumen

El sistema de pruebas recuerda lo que ya comprobó. Si nada ha cambiado, muestra el resultado anterior en menos de un segundo en lugar de ejecutarlo todo otra vez.

## Descripción

### Contexto

Cada vez que se pedía revisar un módulo, se ejecutaban todas sus pruebas, aunque acabaran de pasar.

### Porqué

Esas repeticiones gastaban tiempo y recursos sin aportar información nueva.

### Descripción

- Una prueba solo se repite si cambia algo que pueda afectar a su resultado.
- Los fallos que ya se conocían se cuentan; solo se explican los nuevos.
- La comprobación de que las pruebas detectan errores tiene ahora un límite y revisa solo la parte afectada.

## Contenido del cambio

- Herramienta de pruebas y normas de trabajo del equipo.
- La aplicación no cambia.

## Pendiente / Notas

- La primera revisión de cada módulo sigue siendo completa: a partir de ella se guardan los resultados.
