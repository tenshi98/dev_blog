---
title: "Pruebas al día tras retirar failOperation"
tags:
  - pruebas
  - calidad
---

# Pruebas al día tras retirar failOperation

## Resumen

Las pruebas automáticas vuelven a reflejar cómo funciona hoy la plataforma: de 896 fallos y 20 suites que se caían se pasó a 307 fallos y todas las suites terminan.

## Descripción

### Contexto

Al revertir la migración a `failOperation`, muchas pruebas seguían esperando el patrón anterior, y otras habían quedado atrás por renombres de tablas y rutas.

### Porqué

Una prueba desfasada da falsos fallos y oculta los reales.

### Descripción

Se actualizaron las pruebas de casi todos los módulos sin tocar el código de producción. De los 307 fallos restantes, 159 se deben a que el entorno de línea de comandos no tiene sesión de usuario. Los demás señalan problemas reales del producto, que quedan listados para decidir.

## Contenido del cambio

Detalle técnico y lista de defectos pendientes en `docs/history/2026-11-30_reparacion-pruebas-desfasadas-failoperation--tester.md`.
