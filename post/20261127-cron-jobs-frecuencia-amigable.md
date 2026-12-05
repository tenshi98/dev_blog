---
title: "Elegir la frecuencia de los crones sin saber cron"
tags:
  - cron
  - formularios
---

# Elegir la frecuencia de los crones sin saber cron

## Resumen
El formulario de editar jobs ahora deja elegir la frecuencia con opciones simples y muestra una frase que dice cuándo se ejecutará.

## Descripción

### Contexto
Antes había que escribir una expresión cron (`0 3 * * 0`) o usar botones con diálogos.

### Porqué
Un usuario sin conocimientos técnicos no podía configurar ni entender cuándo corría cada job.

### Descripción
`admin/app/modules/cron/views/cronJobs-formEdit.php` incorpora un selector de frecuencia (minutos, cada hora, todos los días, días de la semana, un día del mes, avanzado), selectores de hora y minuto y un resumen en lenguaje natural. El valor se sigue guardando como la misma expresión cron.

## Contenido del cambio
Ejemplo: marcar lunes y viernes a las 08:00 muestra "Se ejecutará los lunes y viernes a las 08:00" y guarda `0 8 * * 1,5`. Los jobs con expresiones complejas abren directamente en modo Avanzado.

## Notas
Sin breaking changes ni acción requerida.
