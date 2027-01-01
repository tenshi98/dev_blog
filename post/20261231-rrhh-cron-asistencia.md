---
title: "Recursos Humanos: cron de asistencia"
tags:
  - recursos-humanos
  - asistencia
---

# Recursos Humanos: cron de asistencia

## Resumen

Tarea programada que entrega comprobantes de marca, avisa marcas faltantes, consolida correcciones, devenga vacaciones y avisa vencimientos. Las pruebas automáticas están escritas y aún no se han ejecutado.

## Descripción

### Contexto

Segunda fase del módulo de Recursos Humanos. Las marcas se guardaban, pero nada las procesaba después.

### Porqué

El trabajador debe recibir un comprobante de cada marca y las reglas con plazo no pueden depender de que alguien abra una pantalla.

### Detalle

- Se ejecuta cada 5 minutos y nace inactivo: se activa en Crones, junto con el de envío de correos.
- Repetirlo no duplica comprobantes, alertas, devengos ni avisos, y tras detenerse se pone al día.
- Aplica en su fecha los contratos y anexos aprobados.
- Los avisos por correo no llevan detalle; el comprobante lleva los datos de la marca.
