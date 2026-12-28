---
title: "Base del sitio del portal ciudadano"
tags:
  - sistema-gestion-documental
  - portal-ciudadano
---

# Base del sitio del portal ciudadano

## Resumen
Existe el sitio público del portal ciudadano, separado del backoffice, con su estructura, seguridad y diseño base.

## Descripción

### Contexto
Los ciudadanos necesitan un sitio propio para registrarse y enviar trámites sin acceso al sistema interno.

### Porqué
Aislar el sitio público reduce el riesgo: no comparte sesión ni código con el backoffice y solo conoce la clave pública con que se protegen las solicitudes.

### Descripción
Se creó la estructura del sitio, su configuración (base de datos restringida y clave pública), las reglas de seguridad del servidor y las plantillas de encabezado y pie, accesibles y adaptadas a móvil, sin recursos de terceros. Aún no hay pantallas de registro ni trámites.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-083-portal-sitio--developer.md`. Verificado por CLI; no en Apache ni en navegador.
