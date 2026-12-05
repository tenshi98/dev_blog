---
title: "Modo auto del copiloto y LLM del resumen: lado servidor"
tags:
  - asistenteIA
  - asistente_ia_v2
---

# Modo auto del copiloto y LLM del resumen: lado servidor

## Resumen

El servidor ya acepta que el cliente pida la ruta remota en modo auto, y las pantallas reciben el modo del copiloto y el LLM local del resumen.

## Descripción

### Contexto

El copiloto local no tenía forma de volver al proveedor remoto cuando el dispositivo no podía cargar el modelo, y las pantallas no conocían el modo ni el LLM elegido.

### Porqué

Para que el modo auto funcione como describe la especificación: local si se puede y remoto si no, sin reenviar texto al proveedor por fallos de generación.

### Detalle

- `sesion/copilot` y `sesion/resumen` aceptan `remote` (1 o true); solo con el Modo 3 fuerzan la ruta remota. Sin remoto configurado responden 503.
- La pantalla de Conversaciones recibe `copilotMode` y la de Análisis recibe `modeloLocal`, su nombre y su tamaño en MB.
- Los selectores de Opciones del sistema y Core del sistema marcan «no instalado» los LLM no descargados.
- Pendiente: la parte del navegador (`asistente.sesion.js`) la hará otra tarea; hasta entonces no hay cambio visible.
