---
title: "Automatizaciones: decisiones aprobadas y un servicio de notificaciones para todo el admin"
tags:
  - sdd
  - automatizaciones
  - notificaciones
  - decisiones
---

# Automatizaciones: decisiones aprobadas y un servicio de notificaciones para todo el admin

## Resumen

El usuario aprobó las 35 decisiones de diseño del proyecto Automatizaciones y aceptó la licencia de P8P. Cambió una de ellas: en lugar de dejar el nodo «Crear notificación» para más adelante, el admin tendrá un servicio de notificaciones propio, con campana en la cabecera y bandeja «Mis notificaciones», que cualquier módulo puede usar. Todavía no hay código: falta la aprobación final de la spec.

## Descripción

### Contexto

El proyecto `projects/automatizaciones-p8p/` integra en el backoffice el motor de workflows P8P con funcionalidad tipo n8n. Su especificación (anunciada en `docs/change_logs/20261222-automatizaciones-p8p-spec-sdd.md`) tenía 35 decisiones de diseño pendientes y una pregunta abierta sobre la licencia de P8P.

En la propuesta, el tercer nodo nativo («crear notificación») quedaba para una fase 2, porque coreEngine no tenía dónde guardar avisos para los usuarios.

### Porqué

El usuario respondió el cuestionario de decisiones:

- aprobó las decisiones tal como estaban;
- aceptó la licencia (uso como backoffice interno, con la insignia «Powered by p8p.info» visible);
- pidió crear el servicio de notificaciones ya, reutilizable por todo el admin, con destinatarios elegidos uno a uno o por permiso.

### Descripción

- **Decisiones**: D-01 a D-35 quedan marcadas como aprobadas por el usuario el 2026-12-22 en el README del proyecto, en la spec técnica y en la validación. La licencia queda respondida.
- **Antes de diseñar** se volvió a buscar algo reutilizable. Lo que existe con el nombre «notificaciones» son suscripciones a alertas de telemetría, un modal de cobranza y mensajes que desaparecen al recargar; nada sirve como bandeja.
- **Servicio de notificaciones** (ADR-0047):
  - una tabla del núcleo, `core_notificaciones`, que crea el instalador del módulo `sistema`;
  - un helper común, `FunctionsNotificaciones`, que es la única puerta para crear y leer notificaciones;
  - una campana con contador en la cabecera, que se actualiza por AJAX sin cargar cada página;
  - la pantalla «Mis notificaciones», con filtro, detalle, marcar como leída y marcar todas;
  - un cron que purga las antiguas.
- **Nodo «Crear notificación»** en Automatizaciones:
  - notifica a usuarios por correo o a todos los que tienen un permiso;
  - topes de 50 destinatarios por nodo y 200 por ejecución;
  - título y mensaje siempre como texto, nunca como HTML;
  - enlace solo a pantallas del propio admin.
- **Seguridad**: cada usuario ve y marca solo sus notificaciones, ninguna ruta web crea avisos, y la tabla queda fuera del MCP.
- **Plan de trabajo**:
  - nueva TASK-021 para el servicio;
  - TASK-008 incluye el nodo;
  - la documentación y la Revisión general se amplían (21 suites);
  - cuatro casos de prueba nuevos: XSS, enlace externo, envío masivo y acceso a notificaciones ajenas.
- **Registro**: la nota de la segunda pasada de la spec se trasladó a una entrada nueva de history y la original quedó como estaba.

## Contenido del cambio

Hasta ahora, un workflow de Automatizaciones podía avisar por correo, pero nada aparecía dentro del propio sistema. Con este cambio, un workflow puede dejar un aviso en la bandeja de una persona o de todo un equipo. Por ejemplo: «hay un pedido nuevo», «falló la sincronización» o «revisa este documento», con un enlace directo a la pantalla correspondiente.

El servicio no es exclusivo de Automatizaciones: cualquier módulo del admin podrá usar el mismo helper para avisar a sus usuarios, con las mismas garantías:

- solo texto;
- solo enlaces internos;
- cada uno ve únicamente lo suyo;
- topes contra avalanchas.

## Notas

Sin breaking changes: solo cambió documentación. Cuando se implemente, las instalaciones existentes tendrán que ejecutar «Instalar/Actualizar» del módulo `sistema` para crear la tabla de notificaciones. La spec sigue esperando la aprobación final del usuario antes de escribir código.

Entradas relacionadas:

- `docs/history/2026-12-22_automatizaciones-p8p-decisiones-usuario-notificaciones--architect.md`
- `docs/history/2026-12-22_automatizaciones-p8p-spec-sdd--architect.md`
- `docs/change_logs/20261222-automatizaciones-p8p-spec-sdd.md`
