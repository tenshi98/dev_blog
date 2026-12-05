---
title: "Asistente de correos: el Panel de la automatización ya tiene su lógica"
tags:
  - asistente-correos
  - panel
---

# Asistente de correos: el Panel de la automatización ya tiene su lógica

## Resumen

Se implementó la lógica de servidor de la pestaña Panel: resumen, listas recientes, vista previa de envíos simulados y reapertura de dudas vencidas. Aún no tiene pantallas.

## Descripción

### Contexto

Las rutas del Panel estaban declaradas en el instalador pero no había nada que las atendiera.

### Porqué

El Panel es el punto de control diario de una automatización: muestra qué entendió el agente, qué dudas quedan y cuánto cuesta la IA, sin exponer secretos.

### Descripción

El resumen cuenta mensajes, cargas, dudas, avisos, equivalencias, consultas al sistema externo, costo de IA del día frente al tope, casillas con error, destinatarios y últimas corridas. Hay seis listas de las 50 últimas filas. La vista previa de un envío simulado solo lee archivos de la carpeta privada de envíos y se prepara para mostrarse aislada, sin scripts ni recursos externos. «Reabrir vencidas» devuelve a nueva las dudas cuyo enlace caducó y deja constancia en la auditoría.

## Contenido del cambio

Cambio interno de servidor; sin efecto visible hasta que se construyan las vistas.

## Notas

Las pantallas, las pruebas y la revisión del Panel quedan como siguientes tareas.
