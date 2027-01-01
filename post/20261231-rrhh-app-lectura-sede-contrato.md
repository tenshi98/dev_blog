---
title: "La app de trabajadores usa la sede del contrato en sus feriados"
tags:
  - recursos-humanos
  - seguridad
---

# La app de trabajadores usa la sede del contrato en sus feriados

## Resumen

La cuenta de base de datos de la app puede leer, por columnas, lo necesario para conocer la sede del contrato. Sin acceso al sueldo.

## Descripción

### Contexto

La app no podía leer los contratos y usaba la sede de la ficha del trabajador.

### Porqué

Los feriados locales del turno podían corresponder a otra sede.

### Descripción

Se agregó un permiso de lectura de seis columnas de `rrhh_contratos` al script de la cuenta `app_trabajadores`.

## Contenido del cambio

El turno que muestra la app aplica los feriados de la sede del contrato vigente en cada fecha.

## Notas

Acción requerida en instalaciones existentes: el administrador debe ejecutar, con su base de datos y su host:

```sql
GRANT SELECT (`idContrato`, `idTrabajador`, `idSede`, `idEstadoContrato`, `FechaInicio`, `FechaTermino`) ON `<BASE_DE_DATOS>`.`rrhh_contratos` TO 'app_trabajadores'@'localhost';
```
