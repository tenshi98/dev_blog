---
title: "Gestión Documental: helper del árbol de áreas"
tags:
  - Gestión Documental
  - Organización
  - Helper
---

# Gestión Documental: helper del árbol de áreas

## Resumen
Nuevo helper `FunctionsOrganizacionAreas` con el árbol de áreas, sus descendientes, la detección de ciclos y el recálculo de niveles, más su suite de pruebas.

## Descripción

### Contexto
Las áreas institucionales forman un árbol por área padre. Los módulos que vienen después necesitan consultarlo y moverlo sin duplicar reglas.

### Porqué
Cumple RF-078 y RF-079: sin ciclos, sin mover un área bajo su descendiente y con el nivel siempre coherente, con un tope de 10 niveles.

### Detalle
`FunctionsOrganizacionAreas` (`vendors/application/functions_commons/`) ofrece `arbol`, `descendientes`, `esDescendiente` y `recalcularNiveles`. Esta última se ejecuta dentro de la transacción de quien la llama, bloquea las filas afectadas y rechaza, sin escribir, los movimientos que superen los 10 niveles. La suite `FunctionsOrganizacionAreasTesting` (5 pruebas, 56 casos) corre con datos propios que borra al terminar; se ejecutó por CLI sobre la base de desarrollo y salió en verde.
