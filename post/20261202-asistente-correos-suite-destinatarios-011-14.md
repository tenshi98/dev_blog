---
title: "Asistente de correos: suite de pruebas de Destinatarios"
tags:
  - asistente-correos
  - testing
---

# Asistente de correos: suite de pruebas de Destinatarios

## Resumen

Nueva suite `asistenteCorreosDestinatariosTesting` (476 casos, 0 fallos) para el controller de Destinatarios y sus 4 vistas. TASK-011.14 queda hecha.

## Descripción

### Contexto

Destinatarios (TASK-011.1 a 011.13) no tenía pruebas.

### Porqué

Cubrir ids cifrados, anti IDOR (V-19), la regla V-18 (no dejar una automatización activa sin destinatario `duda`) dentro de la transacción, la unicidad compuesta correo-rol, la auditoría sin datos personales y las vistas, de forma que una regresión se detecte.

### Descripción

La suite se ejecutó por CLI junto a las otras 16 del módulo (3868 casos, 0 fallos) y se validó con 84 mutaciones del código productivo, todas detectadas tras cerrar 6 huecos en `testing/`. No se encontraron defectos en el controller ni en las vistas.

## Contenido del cambio

Solo `admin/app/modules/asistenteCorreos/testing/asistenteCorreosDestinatariosTesting.php` y la hoja TASK-011.14.

## Notas

Sin breaking changes. Pendientes: aviso de `UIFormInputs` sin escapar un correo inválido (solo vía BD directa) y recorrido manual en navegador.
