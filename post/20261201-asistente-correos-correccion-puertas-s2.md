---
title: "Asistente Correos: corrección de defectos de las puertas S2"
tags:
  - asistente-correos
  - seguridad
---

# Asistente Correos: corrección de defectos de las puertas S2

## Resumen

`SqlGuard` verifica ahora todas las tablas de cada FROM/JOIN y rechaza calificadores de otra base; `LinkSigner` exige el propósito `duda`; `Operacion::Update` valida el interruptor seguro con la fila bloqueada dentro de la transacción; el host IMAP se guarda recortado.

## Descripción

### Contexto

Las puertas S2 dejaron 7 casos en FALLO.

### Porqué

Cerrar R-S2-1 (bloqueante), R-S2-2 / R-S1-7, la parte transaccional de R-S2-3 y R-S2-9.

### Descripción

Quedan 2 FALLO en Credenciales (invalidar `smtp_last_ok` al cambiar o borrar el SMTP), pendientes de decisión del usuario.

## Contenido del cambio

Código en `functions/agente/ExternalDb/SqlGuard.php`, `functions/agente/Support/LinkSigner.php`, `controller/asistenteCorreosOperacion.php` y `controller/asistenteCorreosCasillas.php`; pruebas y `verify-copies.sh` ajustados. Detalle en `docs/history/2026-12-01_asistente-correos-correccion-puertas-s2--developer.md`. No verificado en navegador.
