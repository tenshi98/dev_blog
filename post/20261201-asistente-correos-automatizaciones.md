---
title: "Asistente Correos: pantalla de Automatizaciones"
tags:
  - asistente-correos
  - backoffice
  - crud-resumen
---

# Asistente Correos: pantalla de Automatizaciones

## Resumen

El módulo Asistente Correos ya tiene su pantalla de Automatizaciones: listado con filtros, alta y ficha con pestañas, donde se editan los datos generales. Una automatización no se borra: se desactiva.

## Descripción

### Contexto

El installer del módulo ya registraba el permiso y las rutas de Automatizaciones, pero faltaban el controlador y las vistas.

### Porqué

Es la base de la rebanada S2 del proyecto: cada empresa cliente se configura como una automatización, y el resto de pestañas (operación, correo, credenciales, destinatarios, equivalencias, reglas, plantillas y panel) cuelgan de su ficha.

### Descripción

Se creó el controlador `asistenteCorreosAutomatizaciones` y 8 vistas. El listado filtra por nombre, activo y modo (prueba o real) y carga por bloques. El alta pide nombre, zona horaria y marca; la fila nace apagada y en modo prueba. En la ficha, la pestaña General edita nombre, zona horaria, marca y activo; activar exige una casilla activa y un destinatario con rol duda. Las pestañas Credenciales y el bloque SMTP solo aparecen con el permiso propio de Credenciales. Se añadió una suite de 351 casos.

## Contenido del cambio

Quien administra el asistente puede crear una automatización, ver sus datos y desactivarla sin perder su historial. Las fechas se muestran en la zona horaria de cada automatización.

## Notas

Sin breaking changes ni acción requerida. Las pestañas de sub-entidades se completan en las tareas siguientes (TASK-007 en adelante).
