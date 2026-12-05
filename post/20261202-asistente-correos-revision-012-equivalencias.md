---
title: "Asistente de correos: revisión de la pestaña Equivalencias"
tags:
  - asistente-correos
  - revision
---

# Asistente de correos: revisión de la pestaña Equivalencias

## Resumen

La pestaña Equivalencias pasa la revisión de código sin bloqueantes; quedan dos puntos por cerrar antes de darla por terminada.

## Descripción

### Contexto

La pestaña permite crear, editar y desactivar las equivalencias entre el texto de un correo y un lugar del catálogo, filtrarlas e importar las de la regla de lugares.

### Porqué

Comprobar de forma independiente la seguridad (ids cifrados, pertenencia a la automatización, bloqueos, escapado) y las pruebas.

### Descripción

Las 18 suites del módulo pasan (4580 casos) y 29 de 29 roturas intencionadas válidas fueron detectadas. Pendiente: actualizar la especificación de la API, y decidir si al editar una equivalencia debe pasar a origen «usuario» y recuperar la salud al quitar la revisión, como hacía el sistema original.

## Contenido del cambio

Sin cambios de código ni visibles para el usuario.

## Notas

Hasta cerrar esos dos puntos la verificación final de la pestaña sigue pendiente.
