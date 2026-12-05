---
title: "Asistente Correos: reglas, plantillas, fechas y límites listos, y primer cron de ingesta"
tags:
  - Asistente Correos
  - Backend
  - Cron
---

# Asistente Correos: reglas, plantillas, fechas y límites listos, y primer cron de ingesta

## Resumen

El módulo Asistente Correos ya tiene las piezas compartidas que usarán sus pantallas: catálogo y validación de reglas y plantillas (con vista previa), conversión de fechas a la zona de cada automatización y límites de plataforma. También queda el cron de ingesta de correos y las vistas previas de envío guardan una ruta relativa.

## Descripción

### Contexto

El motor del asistente ya estaba copiado, pero las pantallas aún no tenían una base común para validar lo que el administrador edita ni para aplicar los topes de la plataforma.

### Porqué

Reglas y plantillas son contenido editable: hay que validarlas antes de guardar. Los topes de gasto de IA, de tamaño de adjuntos y de fallos de proceso los define la plataforma. Y el sistema de tareas programadas necesita un cron propio para leer y procesar los correos.

### Descripción

Se crearon cuatro ayudantes (reglas, plantillas, fechas y límites) con 165 pruebas automáticas; el motor ahora detiene las llamadas a la IA cuando se alcanza el tope diario de la automatización o el global; se creó el cron "Asistente - Ingesta de correos" (cada 10 minutos, nace inactivo) y las vistas previas de los correos de prueba se guardan con ruta relativa al almacenamiento privado.

## Contenido del cambio

- Las plantillas de correo se validan sin permitir scripts, atributos de evento ni variables desconocidas, y se pueden previsualizar con datos de ejemplo y la marca de la automatización.
- Las reglas se validan: JSON correcto y solo acciones y canales conocidos.
- Los informes podrán pedir un rango de fechas locales y convertirlo a UTC, incluso con los cambios de horario de Chile.
- Los límites de plataforma tienen valores por defecto si no están configurados o están fuera de rango.

## Notas

Sin breaking changes. El cron debe activarse manualmente desde la pantalla de crones tras sincronizar. Los límites configurables se podrán editar cuando se implemente la pestaña de Seguridad y sesión.
