---
title: "Modo automático del copiloto y LLM del resumen en el navegador"
tags:
  - asistenteIA
  - asistente_ia_v2
  - frontend
---

# Modo automático del copiloto y LLM del resumen en el navegador

## Resumen

El copiloto de Conversaciones vuelve al proveedor remoto cuando el dispositivo no puede cargar el modelo local, y el análisis de resumen muestra qué modelo se descargará.

## Descripción

### Contexto

Con el modo automático, el servidor decide usar el modelo local si está instalado, pero el navegador puede no poder cargarlo (sin memoria o sin aceleración gráfica). Hasta ahora el usuario veía un error.

### Detalle

- En modo automático, si el navegador no puede cargar el modelo, el consejo del copiloto y el resumen de «Cerrar y resumir» se piden entonces al proveedor remoto y se indica «remoto (el dispositivo no puede cargar el modelo local)». Un fallo de generación no vuelve a remoto, y el modo local nunca lo hace.
- El aviso al elegir una skill explica ahora adónde va el texto según el modo: al proveedor, solo al dispositivo, o a ambos.
- En Análisis de texto, el cuadro de descarga de la tarea resumen muestra el nombre y el tamaño aproximado del modelo de lenguaje configurado.
- Pendiente de probar en navegador con ambos modelos.
