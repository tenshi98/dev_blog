---
title: "Asistente Correos: el agente que lee tus correos ya tiene proyecto y plan de integración"
tags:
  - Asistente Correos
  - SDD
  - Arquitectura
  - Automatizaciones
---

# Asistente Correos: el agente que lee tus correos ya tiene proyecto y plan de integración

## Resumen

Se preparó el proyecto completo para integrar el agente supervisor de correos (lee correos de transporte, los entiende con IA, cruza con el sistema del cliente y avisa) como un módulo nuevo de coreEngine, con su categoría de permisos propia. Todavía no hay código: queda pendiente la aprobación del plan.

## Descripción

### Contexto

El agente existía como una aplicación independiente (carpeta de integración) con su propio administrador, sus propios usuarios y su API. coreEngine ya tiene un motor de tareas programadas, informes, widgets y una configuración de plataforma, pero no tenía nada para leer correos con IA.

### Porqué

Para que las empresas clientes se administren desde el mismo backoffice (Automatizaciones en lugar de Clientes), con los permisos, los informes y el dashboard del resto del sistema, sin mantener dos aplicaciones.

### Descripción

Se generó el proyecto \`projects/asistente-correos/\`: requisitos, especificaciones funcional, técnica, de base de datos (21 tablas), de rutas y de seguridad, la arquitectura del módulo y un árbol de 457 tareas pequeñas agrupadas en 31 entregables y 10 fases. Además se redactó la decisión de arquitectura 0033 (propuesta) y se anotó el módulo en el inventario.

## Contenido del cambio

- Automatizaciones con pestañas (General, Operación, Correo, Credenciales, Panel, Destinatarios, Equivalencias, Reglas, Plantillas), informes (Dudas, Avisos, Correos enviados, Costos IA, Log MCP, Corridas) y widgets del dashboard.
- Páginas públicas de un clic para responder dudas, valorar avisos y conectar casillas, con enlaces firmados de un solo uso.
- Una pestaña nueva «Seguridad y sesión» en la configuración de la plataforma (sesión, bloqueo de login, largo de contraseña y retenciones), con los valores actuales como punto de partida.
- Las credenciales de cada empresa se guardan cifradas y las conexiones salientes están protegidas contra accesos a la red interna.

## Notas

Sin breaking changes ni acción requerida: no se modificó código. Antes de implementar hay que aprobar el plan y responder las preguntas abiertas del README del proyecto; además se recomienda rotar las credenciales que figuran en los archivos de la carpeta de integración original.
