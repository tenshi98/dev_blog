---
title: "Correcciones en CRM, gestión documental y máquinas"
tags:
  - correcciones
  - pruebas
---

# Correcciones en CRM, gestión documental y máquinas

## Resumen

Se cierran transacciones que quedaban abiertas al rechazar una operación y se agrega la ubicación de las máquinas en instalaciones anteriores.

## Descripción

### Contexto

La última pasada de pruebas tenía fallos en CRM, gestión documental, máquinas y la plataforma.

### Porqué

Varios correspondían a defectos reales del código.

### Descripción

Detalle técnico en `docs/history/2026-12-31_crm-documental-maquinas-pruebas-en-rojo--developer.md`.

## Contenido del cambio

Las notificaciones del CRM y los componentes de máquinas rechazan los datos inválidos sin dejar operaciones a medias; crear un documento incompleto ya no genera avisos internos.

## Notas

Instalar `20261231_01_maquinas_ubicacion.sql` desde Plataforma > Actualizador de Base de Datos.
