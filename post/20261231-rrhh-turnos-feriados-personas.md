---
title: "Recursos Humanos: turnos, feriados y configuración de personas"
tags:
  - recursos-humanos
  - asistencia
---

# Recursos Humanos: turnos, feriados y configuración de personas

## Resumen

Pantallas para definir turnos y feriados, asignar turnos y ajustar los parámetros de personas. Las pruebas automáticas están escritas y aún no se han ejecutado.

## Descripción

### Contexto

Segunda fase del módulo de Recursos Humanos. El cálculo de asistencia ya existía, sin pantallas para sus datos.

### Porqué

El cálculo necesita turnos, feriados y parámetros que se puedan mantener desde el backoffice.

### Detalle

- Turnos en Configuración, con ciclo de 1 a 56 días. Un turno en uso se copia.
- Asignación individual o masiva, con vista previa.
- Feriados generales o por sede.
- Pestaña Personas con sus rangos validados.
- Una salida suelta ya no deja incompleto un día con un par correcto.
- Con medio día de permiso, la otra mitad sin marcas cuenta como media ausencia.
