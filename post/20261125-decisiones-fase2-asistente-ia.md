---
title: "Decisiones de la Fase 2 del Asistente IA: nombre de archivo, Actas, topes de audio y exportación con traducción"
tags:
  - asistenteIA
  - asistente_ia_v2
  - planificacion
---

# Decisiones de la Fase 2 del Asistente IA

## Resumen

Se han fijado las decisiones pendientes de la Fase 2 y se han planificado los cambios que de ellas se derivan; todavía no hay código nuevo.

## Descripción

### Contexto

La revisión de la Fase 2 dejó dudas sobre el Transcriptor, las Actas, los límites de audio y la exportación del Traductor.

### Porqué

Para cerrar la fase con un comportamiento claro y documentado antes de la prueba final.

### Detalle

- El Transcriptor guardará el nombre real del audio y su listado tendrá un botón «Sesión» en cada fila propia; el filtro por idioma se corregirá.
- Los audios de hasta 200 MB y 60 minutos serán solo del Transcriptor; Conversaciones y Traductor mantienen 100 MB. Los audios Ogg, M4A y WebM de más de 30 minutos se rechazarán con un mensaje claro.
- Las Actas podrán quitar el vínculo con una conversación o transcripción; sus reglas quedan documentadas.
- El archivo exportado del Traductor incluirá original y traducción.
- Hará falta ejecutar «Actualizar Modulo» para registrar la ruta nueva de Actas.
