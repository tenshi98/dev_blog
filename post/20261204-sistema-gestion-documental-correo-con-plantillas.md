---
title: "Sistema de gestión documental: correos con plantillas del sistema"
tags:
  - correo
  - plantillas
  - sistema-gestion-documental
---

# Sistema de gestión documental: correos con plantillas del sistema

## Resumen

El proyecto sistema-gestion-documental ahora planifica sus avisos por correo con las plantillas administrables del sistema, en lugar de armar el HTML dentro del módulo.

## Descripción

### Contexto

El plan usaba `MailSender` y HTML propio, que ya no corresponden a cómo envía correo la plataforma.

### Porqué

Mantener la especificación alineada con el envío unificado y poder editar los textos desde Plataforma > Plantillas de Correo.

### Descripción

Se actualizaron spec, requisitos, arquitectura y tasks, y se añadió `TASK-093` para registrar seis casos de correo (recepción, informado, firma pendiente, firma externa, respaldo listo y activación de ciudadano).

## Contenido del cambio

Los avisos del módulo podrán editarse sin tocar código y activarse o desactivarse por caso. Los correos usan la identidad de la plataforma; el portal ciudadano conserva su propio envío.

## Notas

Todavía no se implementó nada: solo cambió la planificación.
