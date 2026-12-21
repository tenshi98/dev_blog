---
title: "Corregido el doble escape de textos en las vistas de reservas de servicios"
tags:
  - frontend
  - fix
  - reservas_servicios
---

# Corregido el doble escape de textos en las vistas de reservas de servicios

## Resumen
Los textos con `<`, `"` o `&` en el módulo de reservas de servicios ya no se muestran con entidades visibles (`&lt;b&gt;`).

## Descripción

### Contexto
El framework ya escapa todo lo que llega a la vista y estas pantallas lo volvían a escapar, así que un nombre, una observación o un título con esos caracteres salía deformado en listados, fichas, resúmenes y la vista de impresión.

### Porqué
Es la primera tanda del barrido decidido en `docs/architecture/ui/output-escaping.md`: escapar una sola vez, sin perder la protección contra XSS.

### Descripción
41 vistas del módulo pasan a escapar los datos que vienen del framework sin recodificar entidades ya presentes. Las fechas y los valores calculados en la propia vista no se tocaron. Se comprobó con renderizados reales antes y después (dos valores de prueba, uno con HTML y otro con una entidad literal) y con las 15 suites del módulo, que quedaron igual que antes del cambio tras ajustar 16 comprobaciones que leían el texto antiguo del código.

## Contenido del cambio
Vistas de `admin/app/modules/reservas_servicios/views` y cuatro suites de pruebas del mismo módulo. Efecto lateral: el enlace de WhatsApp de solicitudes deja de duplicar el `&`.

## Notas
Siguen con doble escape los campos que pasan por `Fnc_FormInputs` (decisión pendiente) y quedan por hacer las demás tandas. Ver el registro técnico `2026-12-10_barrido-doble-escape-reservas-servicios--developer.md`.
