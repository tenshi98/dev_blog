---
title: "Idempotencia de escrituras"
tags:
  - seguridad
  - facturacion
  - bodegas
  - arquitectura
---

# Idempotencia de escrituras

## Resumen

Las altas críticas (pagos, documentos de facturación, movimientos de bodega) ya no se duplican por doble clic, reintento de red o reintento tras 419. La regla queda documentada para los CRUD futuros.

## Descripción

### Contexto

Las escrituras eran atómicas y seguras ante concurrencia, pero repetir la misma petición repetía el efecto. El token CSRF es por sesión y no distingue un reintento de una operación nueva.

### Porqué

Evitar pagos duplicados, stock doble y documentos repetidos, y dejar una solución estándar para los módulos nuevos.

### Descripción

- **Clave de operación**: el navegador envía `X-Idempotency-Key` en toda escritura AJAX; `IdempotencyKey::guard` (en `ControllerBase::beforeroute`) ejecuta la operación una sola vez y reproduce la respuesta en los reintentos. Tabla `core_idempotencia`, purga diaria por cron.
- **Guardas de negocio** con 409: documento (tipo + tipo de documento + entidad + número, de modo que dos proveedores pueden repetir número), pago (misma referencia y medio de pago en el documento) y movimiento de bodega (uno por factura).
- Documentación: ADR-0034, `docs/architecture/security/idempotency.md` y caso de escritura 12.

## Contenido del cambio

Para instalaciones existentes, ejecutar `InstallModule()` del módulo `sistema` para crear la tabla; hasta entonces el mecanismo no actúa.
