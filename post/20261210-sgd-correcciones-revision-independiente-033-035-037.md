---
title: "Correcciones menores del módulo documental tras la revisión independiente"
tags:
  - documental
  - fix
---

# Correcciones menores del módulo documental tras la revisión independiente

## Resumen
Se editan bandejas compartidas con un usuario ya inactivo, el detalle de auditoría conserva el texto original del JSON, el tope de filas por bloque deja de estar duplicado y el README cita `digitalizados/`.

## Descripción

### Contexto
La revisión independiente de las tareas 033, 035 y 037 dejó cuatro puntos menores que se aprobaron corregir tal cual.

### Porqué
El propietario no podía inactivar una bandeja compartida si el usuario compartido ya estaba inactivo; el detalle de auditoría mostraba `&lt;` literal como `<`; el límite de 200 filas estaba escrito en dos sitios; y el README omitía una carpeta de almacenamiento.

### Detalle
- Bandejas compartidas: el usuario compartido debe estar activo al crear la fila o al cambiarlo por otro; editar el resto de campos ya no lo exige.
- Auditoría: el JSON Antes/Después se muestra con las entidades literales intactas y el HTML sigue neutralizado.
- Bandejas: el helper expone `FunctionsDocumentalBandejas::limiteMaximo()` y el controlador lo usa; el comportamiento no cambia.
- README del módulo: añadida la carpeta `digitalizados/` (Ventanilla).
- Pruebas ajustadas y ampliadas; las cuatro suites afectadas pasan sin fallos.

Memoria técnica: `docs/history/2026-12-10_sgd-correcciones-revision-independiente-033-035-037--developer.md`.
