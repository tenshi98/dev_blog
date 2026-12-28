---
title: "Especificación de Automatizaciones: P8P integrado en el admin con funcionalidad tipo n8n"
tags:
  - sdd
  - automatizaciones
  - p8p
  - workflows
---

# Especificación de Automatizaciones: P8P integrado en el admin con funcionalidad tipo n8n

## Resumen

Se escribió la especificación SDD completa del proyecto `projects/automatizaciones-p8p/`. El proyecto integra el motor de workflows P8P en el backoffice con:

- un mantenedor de nodos (incluida la creación de nodos nuevos sin programar) y de conectores;
- un editor visual sin React;
- las piezas de n8n que P8P no traía.

Todavía no hay código: la spec espera la aprobación del usuario.

## Descripción

### Contexto

P8P es un motor de workflows en PHP que trae su propio login, su conexión a la base de datos, `.env`, CORS abierto y un editor en React con Tailwind.

El usuario quiere tenerlo dentro de `admin/` con:

- la categoría de menú «Automatizaciones»;
- solo PHP, HTML, jQuery y Bootstrap, porque el servidor solo corre Apache;
- la funcionalidad de n8n.

### Porqué

Es un módulo nuevo con un motor externo, rutas públicas y cambios en piezas compartidas, por lo que necesita una especificación aprobada antes de programar. Además hay varias decisiones de seguridad que conviene fijar antes:

- cómo crear nodos sin ejecutar PHP desde la web;
- cómo evitar peticiones a la red interna;
- cómo exponer webhooks sin abrir CSRF ni CORS.

### Descripción

- **El motor como librería del módulo**:
  - Va en `functions/p8p/`, con sus librerías en `vendors/libs/automatizaciones/` y las tablas renombradas a `automatizaciones_*` (9 tablas).
  - Los secretos se cifran con una clave derivada de `ENCODE_KEY_3`.
  - No se usa el login, el `.env` ni el instalador propios de P8P.
- **Mantenedor de nodos**:
  - Los nodos de código se sincronizan con la base de datos; se pueden renombrar, cambiar de icono o categoría, desactivar y ajustar los textos de sus parámetros.
  - Los nodos nuevos son declarativos: parámetros y una plantilla HTTP segura (solo `https`, host fijo, guarda contra SSRF).
- **Conectores** de tipo token, usuario y contraseña, cabecera propia y OAuth2 (plantillas de Google, Microsoft y Slack, con `state` de un solo uso y PKCE). El secreto nunca vuelve a la pantalla.
- **Editor visual**:
  - Construido con Drawflow, jQuery y Bootstrap.
  - Usa una capa de traducción de puertos que mantiene el formato de P8P.
  - Incluye inspector, autocompletado de expresiones, probar nodo y datos fijados.
- **Piezas tipo n8n**:
  - Schedule Trigger, Webhook con respuesta, sub-workflows y workflow de error con aviso por correo.
  - Reintentos y «continuar ante error» por nodo, y variables globales.
  - Historial con Excel y reejecución, worker por cron cada minuto, purga por retención, dos nodos nativos («Consultar datos» y «Enviar correo») y cuatro widgets.
- **Plan de trabajo**: 20 tasks de entregable, ordenadas en tres rebanadas, que terminan en una Revisión general con 19 suites.

## Contenido del cambio

Documentos nuevos en `projects/automatizaciones-p8p/`:

- requisitos;
- cinco specs: funcional, técnica, base de datos, API y seguridad;
- arquitectura;
- tasks;
- validación, con la cobertura de requisitos y los 18 casos de riesgo a verificar.

También se crea el ADR-0046 en estado propuesta. La memoria técnica está en `docs/history/2026-12-22_automatizaciones-p8p-spec-sdd--architect.md`.

## Notas

Sin breaking changes. Antes de implementar, el usuario debe:

- aprobar la spec y las 27 decisiones propias del architect;
- confirmar que la licencia de P8P (que exige mostrar «Powered by p8p.info» y prohíbe ofrecerlo como servicio alojado comercial) es compatible con el uso previsto.

Prerrequisitos de instalación: la categoría 19 creada con el INSERT del usuario y el módulo de crones instalado.
