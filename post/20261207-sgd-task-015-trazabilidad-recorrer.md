---
title: "Gestión Documental: recorrido del documento y fechas del módulo"
tags:
  - Gestión Documental
  - Trazabilidad
  - Recorrido
---

# Gestión Documental: recorrido del documento y fechas del módulo

## Resumen
El helper de trazabilidad ya registra el recorrido de cada documento y usa la zona horaria configurada del módulo para todas sus fechas.

## Descripción

### Contexto
La primera parte del helper cubría la auditoría; faltaba el recorrido (quién hizo qué con el documento) y las fechas dependían de la zona del servidor.

### Porqué
El recorrido debe conservar el nombre y el cargo de quien actuó aunque después cambien, y las fechas deben ser siempre las del módulo (RF-033, RF-060 a RF-062, RF-100).

### Detalle
Cada evento del recorrido guarda el documento, el actor (con nombre y cargo copiados en ese instante), la acción de las 22 posibles, un comentario, el usuario destinatario y la fecha. Un evento inválido, un documento inexistente o un destinatario inexistente producen un error y no dejan nada escrito. Auditoría y recorrido comparten un único reloj, el de la configuración del módulo, y no dependen de la zona del servidor. Se verificó con 339 casos de prueba contra la base de datos real y mutaciones deliberadas, sin tocar usuarios.
