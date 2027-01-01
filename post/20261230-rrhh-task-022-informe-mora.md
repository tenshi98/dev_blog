---
title: "Recursos Humanos: informe de mora y aviso"
tags:
  - recursos-humanos
  - mora
  - informes
---

# Recursos Humanos: informe de mora y aviso

## Resumen

Nuevo informe de mora y aviso automático cuando hay cuotas de préstamos que entran en mora.

## Informe

- Una fila por préstamo con cuotas vencidas, repartidas en 1 a 30, 31 a 60, 61 a 90 y más de 90 días.
- Filtros por trabajador, sede y tipo de préstamo, detalle de las cuotas y exportación a Excel.
- En préstamos en UF, sin la UF del día los montos en pesos quedan vacíos y se avisa.

## Aviso

El proceso diario de avisos notifica a quienes tienen permiso sobre el informe cuántas cuotas entraron en mora, sin montos ni nombres. Cada cuota se avisa una sola vez.

## Para instalaciones ya en uso

Instalar en Plataforma > Actualizador de Base de Datos el archivo `20261230_01_recursosHumanos_informe_mora_detalle.sql`, que habilita el detalle.
