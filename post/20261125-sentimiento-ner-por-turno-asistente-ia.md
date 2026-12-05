---
title: "Asistente IA: sentimiento y entidades por turno"
tags:
  - asistenteIA
  - asistente_ia_v2
  - sesiones
---

# Asistente IA: sentimiento y entidades por turno

## Resumen

Las sesiones de Conversaciones pueden mostrar, junto a cada turno, un chip de sentimiento y chips con las personas, organizaciones y lugares mencionados. Está desactivado por defecto.

## Descripción

### Contexto

Es el primer paso de la Fase 3 del Asistente IA. Ya se pueden transcribir, traducir y guardar turnos; faltaba analizarlos.

### Porqué

Dar una lectura rápida del tono de cada intervención y de quién o qué se nombra, sin enviar nada a terceros: los dos modelos se descargan al catálogo local del servidor y se ejecutan en el navegador.

### Detalle

- Dos modelos nuevos en el catálogo: sentimiento multilingüe (licencia MIT) y NER multilingüe (licencia AFL-3.0, que exige conservar el aviso y la atribución; el aviso visible llegará con la vista de modelos y el README).
- La tabla de turnos gana las columnas `Sentimiento` y `Entidades`; se crean al pulsar «Actualizar Modulo».
- En la sesión aparece el interruptor «Sentimiento y entidades por turno». Si los modelos no están descargados, avisa y sigue apagado.
- El servidor valida lo que recibe: el sentimiento solo puede ser positivo, neutro o negativo y las entidades una lista corta de pares tipo/valor.
- Pendiente: mostrar los chips en el detalle de la conversación (falta una hoja para pasar los datos a la vista), pruebas automáticas del módulo y verificación en navegador.
