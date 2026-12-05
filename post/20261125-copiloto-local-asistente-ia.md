---
title: "Copiloto local configurable del asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - sistema
---

# Copiloto local configurable del asistente IA

## Resumen

El administrador puede elegir si el copiloto del asistente usa el proveedor remoto, un modelo que corre en el navegador o ambos en automático.

## Descripción

### Contexto

El copiloto y el resumen de conversaciones solo funcionaban con el servicio de IA remoto configurado en la plataforma.

### Detalle

En Opciones del sistema y en Core del sistema aparecen el modo del copiloto y el modelo local. En modo local el servidor prepara el mensaje y el navegador genera la respuesta con el modelo descargado; el resultado visual se limpia en el servidor antes de mostrarse y el resumen se guarda desde el navegador. Si el modelo local no está instalado, el modo local da un aviso claro y el automático usa el remoto. El resumen de Análisis también puede generarse con el modelo local.

### Pendiente

Falta probarlo en el navegador con los modelos descargados y ejecutar «Actualizar Modulo» para registrar la nueva ruta.
