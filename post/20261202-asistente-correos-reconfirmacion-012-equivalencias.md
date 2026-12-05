---
title: "Asistente de correos: pestaña Equivalencias revisada y aprobada"
tags:
  - asistente-correos
  - equivalencias
  - revision
---

# Asistente de correos: pestaña Equivalencias revisada y aprobada

## Descripción

### Contexto
La pestaña Equivalencias había quedado con dos puntos abiertos tras la primera revisión: al editar una equivalencia no se actualizaba su origen ni su salud, y la lista no distinguía el tipo de equivalencia.

### Qué se comprobó
Una segunda revisión independiente confirmó que ahora, al cambiar el lugar o su identificador, el origen pasa a «usuario»; al quitar la marca de revisión, la salud vuelve a 100; el formulario nunca puede fijar esos valores; y solo se muestran y editan las equivalencias de tipo lugar. Se ejecutaron las 18 suites del módulo (4653 casos, sin fallos) y 33 mutaciones propias del código, todas detectadas por las pruebas.

### Resultado
Sin bloqueantes ni advertencias; la tarea de verificación de integración queda cerrada. Queda una sugerencia menor sobre el mensaje de las pruebas cuando el servidor no permite lanzar procesos.
