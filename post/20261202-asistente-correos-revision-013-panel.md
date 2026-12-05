---
title: "Asistente de correos: revisión del Panel de la automatización"
tags:
  - asistente-correos
  - revision
  - panel
---

# Asistente de correos: revisión del Panel de la automatización

## Resumen

El Panel pasa la revisión de código sin bloqueantes; queda un fallo del filtro de la vista previa por corregir y una actualización de la especificación.

## Descripción

### Contexto

El Panel muestra el resumen de la automatización, seis listas, la vista previa de un envío simulado y la acción de reabrir dudas vencidas.

### Porqué

Comprobar de forma independiente los ids cifrados, la ausencia de datos sensibles, el aislamiento entre automatizaciones, la vista previa en un marco aislado y los bloqueos de la reapertura.

### Descripción

Las 19 suites del módulo pasan (5425 casos) y 70 de 72 roturas intencionadas fueron detectadas (las otras 2 no tenían efecto real). Se encontró que el filtro que quita las etiquetas `<meta>` y `<base>` de la vista previa puede volver a formarlas cuando vienen partidas por otra etiqueta, de modo que una redirección automática sigue pasando. Debe corregirse y cubrirse con pruebas. Además, la especificación de la API del Panel debe reflejar el parámetro de la automatización en la vista previa y los códigos 400/404 reales.

## Contenido del cambio

Sin cambios de código ni visibles para el usuario.

## Notas

Hasta cerrar esos dos puntos la verificación final del Panel sigue pendiente.
