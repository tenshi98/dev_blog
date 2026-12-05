---
title: "Asistente de correos: segunda revisión del Panel"
tags:
  - asistente-correos
  - revision
  - panel
---

# Asistente de correos: segunda revisión del Panel

## Descripción

### Contexto
Tras corregir la vista previa del Panel para que no deje pasar etiquetas partidas, y actualizar la documentación y las pruebas, se revisó de nuevo de forma independiente.

### Qué se comprobó
La vista previa neutraliza todas las variantes probadas (46 a mano y 120 000 generadas) y la documentación coincide con el código. Se detectó un punto nuevo: un correo con cientos de miles de `<a` seguidos hace que la vista previa tarde segundos o minutos. Solo lo puede provocar quien edita plantillas.

### Resultado
La verificación de integración del Panel queda pendiente hasta acotar ese coste (corrección de una línea ya propuesta y comprobada). Las 19 suites del módulo pasan sin fallos.
