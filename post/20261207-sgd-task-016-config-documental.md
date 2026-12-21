---
title: "Gestión Documental: configuración global y hora de Chile"
tags:
  - Gestión Documental
  - Configuración
  - Zona horaria
---

# Gestión Documental: configuración global y hora de Chile

## Resumen
Nuevo helper `FunctionsDocumentalConfig`: lee la configuración global del módulo y ofrece la hora de negocio en horario de Chile, el semáforo de vencimiento y el formato de fechas chileno.

## Descripción

### Contexto
El módulo documental necesita una única fuente de la configuración (zona horaria, umbrales del semáforo) y de la fecha y hora actuales, sin depender de la zona global del servidor ni de la hora de MySQL.

### Porqué
Cumple RF-023 y RF-094: la hora de negocio es siempre la de Chile (con su cambio de hora de verano resuelto por PHP) y las fechas se muestran como `dd-mm-aaaa HH:mm`.

### Detalle
La configuración se lee una vez por petición y, si falta, el sistema falla en lugar de inventar valores. La zona horaria configurada solo se acepta si es un identificador válido; con cualquier otro valor se usa `America/Santiago`. El semáforo cuenta días de calendario hasta el vencimiento: verde desde 5 días, amarillo desde 2, rojo con 0 o 1 y vencido con días negativos (umbrales editables). Las horas que no existen o se repiten en los cambios de hora de 2026 (6 de septiembre 00:30 y 4 de abril 23:30) se muestran tal cual, sin error. Se verificó con 189 casos de prueba y 7 mutaciones deliberadas, y se contrastó con la base de zonas de PHP.
