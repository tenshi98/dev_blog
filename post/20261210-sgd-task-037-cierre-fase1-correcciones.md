---
title: "Corregidas las bandejas y la ficha de configuración documental, y cerrada la Fase 1"
tags:
  - documental
  - bandejas
  - sistema-gestion-documental
---

# Corregidas las bandejas y la ficha de configuración documental, y cerrada la Fase 1

## Resumen
La lista de bandejas del sistema documental ya carga, y la ficha de configuración deja de fallar con el nivel de errores real del sistema. Con esto se cierra la Fase 1.

## Descripción

### Contexto
Al recorrer el módulo de punta a punta se vio que las bandejas devolvían siempre un error de filtro y que la ficha de configuración fallaba al mostrar la zona horaria.

### Porqué
Las bandejas pedían 2500 filas por bloque y la consulta solo admite 200. El selector de zona horaria omitía una opción obligatoria.

### Descripción
- Las bandejas piden como máximo 200 filas por bloque y siguen cargando el resto con la carga incremental.
- El selector de zona horaria recibe su opción `BASE`.
- Las suites de Bandejas y de Configuración ahora cubren ambos casos (la de Configuración valida con todos los avisos activos).
- Se repitió el recorrido completo y las 22 suites del módulo: 6 283 casos, 0 fallos.
- Los criterios de cierre se ajustaron a la especificación (9 helpers y `Abrir` sin auditoría); es una decisión del usuario pendiente de validación del Architect.

## Contenido del cambio
Cambios en `documentalBandejas.php`, `documentalConfiguracion-Resumen.php` y sus dos suites. El paso del recorrido con tres usuarios no se pudo probar porque solo existen dos.
