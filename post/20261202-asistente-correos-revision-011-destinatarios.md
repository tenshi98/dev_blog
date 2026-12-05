---
title: "Asistente de correos: revisión de la pestaña Destinatarios"
tags:
  - asistente-correos
  - revision
---

# Asistente de correos: revisión de la pestaña Destinatarios

## Resumen

La pestaña Destinatarios pasa la revisión de código sin bloqueantes; queda una corrección de documentación antes de cerrarla.

## Descripción

### Contexto

La pestaña permite alta, edición y borrado de quien recibe dudas, avisos y resúmenes de una automatización.

### Porqué

Comprobar de forma independiente la seguridad (ids cifrados, pertenencia a la automatización, regla de no quedarse sin decisor) y las pruebas.

### Descripción

Las 17 suites del módulo pasan (3868 casos) y 22 de 23 roturas intencionadas fueron detectadas. Pendiente: actualizar la especificación de la API con el identificador de automatización obligatorio.

## Contenido del cambio

Sin cambios de código ni visibles para el usuario.

## Notas

Se anota como diferido un fallo del componente compartido de formularios, que muestra sin escapar un valor inválido en un aviso (bajo riesgo aquí).
