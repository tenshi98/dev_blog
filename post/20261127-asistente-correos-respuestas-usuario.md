---
title: "Asistente Correos: decisiones del usuario incorporadas al plan"
tags:
  - Asistente Correos
  - SDD
---

# Asistente Correos: decisiones del usuario incorporadas al plan

## Resumen
Se resolvieron todas las preguntas abiertas del plan del Asistente Correos y se ajustó la especificación: permiso propio para Credenciales, retenciones con piso mínimo y exclusión de correos de terceros del mapeo de la IA.

## Descripción

### Contexto
El plan tenía diez preguntas pendientes.

### Porqué
Cerrar el plan antes de implementar.

### Descripción
Las credenciales pasan a un permiso aparte (10 permisos en total); la auditoría se retiene al menos 30 días y los intentos de login al menos 1 día (0 = no borrar); `mensajes` y `adjuntos` quedan fuera del mapeo de la IA. El resto de respuestas confirmó lo propuesto.

## Contenido del cambio
Quien edite una automatización ya no ve ni reemplaza sus credenciales sin el permiso nuevo.

## Notas
Sin breaking changes: aún no hay código. Queda por confirmar el nombre y los niveles del permiso nuevo.
