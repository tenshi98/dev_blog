---
title: "Asistente de correos: ya se pueden gestionar las equivalencias de una automatización"
tags:
  - asistente-correos
  - equivalencias
---

# Asistente de correos: ya se pueden gestionar las equivalencias de una automatización

## Resumen

La pestaña Equivalencias tiene su lógica: buscar, crear, editar y desactivar equivalencias e importar la semilla de lugares.

## Descripción

### Contexto

Cada automatización aprende a qué lugar del catálogo corresponde un texto escrito en los correos. Hasta ahora no había forma de revisarlo ni corregirlo a mano.

### Porqué

Una equivalencia errónea hace que el asistente resuelva mal un lugar; hay que poder corregirla, desactivarla o sembrar las conocidas.

### Descripción

Se creó el controlador de Equivalencias. El texto se normaliza como lo hace el motor; no puede haber dos equivalencias activas para el mismo texto en una automatización; las equivalencias no se borran, se desactivan. Importar la semilla crea las que falten a partir de la regla de lugares (la del cliente o, si no hay, la global) sin pisar las existentes. Los identificadores viajan cifrados y se comprueba que la equivalencia pertenece a la automatización indicada.

## Contenido del cambio

`admin/app/modules/asistenteCorreos/controller/asistenteCorreosEquivalencias.php` y las hojas TASK-012.1 a 012.11. Pendientes las vistas, la suite de pruebas y la revisión.
