---
title: "Recursos Humanos: correos de tareas programadas y otros arreglos"
tags:
  - recursos-humanos
  - correccion
---

# Recursos Humanos: correos de tareas programadas y otros arreglos

## Resumen

Las tareas programadas vuelven a enviar correo, un aviso de denuncia que no sale se reintenta y se corrigen errores en contratos, solicitudes y capacitaciones.

## Descripción

### Contexto

Las pruebas en navegador de la fase 2 encontraron defectos.

### Porqué

Impedían enviar avisos, descargar el contrato o inscribir trabajadores en una capacitación.

### Descripción

Corregidos: envío de correo desde `admin/cron.php`, reintento de avisos, botón de PDF del contrato, fechas de solicitudes, selección múltiple en los formularios, título de los correos y cantidades en los acuses de elementos de protección.

## Contenido del cambio

El detalle técnico está en `docs/history/2026-12-31_rrhh-defectos-navegador-fase2--developer.md`.

## Notas

Sin breaking changes ni acción requerida.
