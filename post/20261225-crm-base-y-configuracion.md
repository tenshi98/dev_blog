---
title: "CRM: base del módulo y configuración"
tags:
  - crm
  - coreEngine
---

# CRM: base del módulo y configuración

## Resumen

Primera entrega del CRM de coreEngine: instalador, funciones comunes y las pantallas de catálogos, parámetros, equipos y usuarios.

## Descripción

### Contexto

El CRM estaba especificado y dividido en tareas, sin código.

### Porqué

Las fases de cuentas, leads, actividades, casos y campañas necesitan una base común: tablas de configuración, visibilidad por usuario y registro de cambios.

### Descripción

Se creó `admin/app/modules/crm/` con su instalador (8 tablas), los helpers `FunctionsCrm*` y cinco controladores con sus vistas y suites de pruebas.

## Contenido del cambio

- Catálogos editables (orígenes, sectores, motivos de pérdida y otros).
- Parámetros del CRM con validación según el tipo de dato.
- Equipos con miembros y marca de líder.
- Configuración por usuario: alcance de visibilidad, firma, capacidad y participación en el reparto.
- Auditoría de cambios campo a campo.

## Notas

Para usarlo hay que instalar o actualizar el módulo CRM y asignar sus permisos. Las pantallas se probaron por línea de comandos; falta revisarlas en el navegador.
