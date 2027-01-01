---
title: "Recursos Humanos: app y portal más resistentes"
tags:
  - recursos-humanos
  - seguridad
---

# Recursos Humanos: app y portal más resistentes

## Resumen

Se corrigen los hallazgos de la auditoría de la app de asistencia y del portal de trabajadores.

## Descripción

### Contexto

Una revisión encontró límites incompletos y que bastaba conocer un RUT para bloquear una cuenta.

### Porqué

El trabajador debe poder entrar y marcar aunque otra persona intente impedirlo.

### Descripción

Detalle en `docs/history/2026-12-31_rrhh-correcciones-auditoria-app-portal--developer.md`. Las suites están sin ejecutar.

## Contenido del cambio

El bloqueo por claves erradas es por cuenta y red. La app limita las marcas y rechaza las del futuro. El portal funciona
detrás de un proxy y no muestra errores. El usuario de base de datos del portal lee menos columnas.

## Notas

El administrador debe instalar el archivo de actualización `20261231_05`, volver a aplicar los permisos MySQL y declarar
sus proxies (`PORTAL_PROXIES`, `APP_PROXIES`).
