---
title: "Plantillas de correo del sistema y envío unificado por SMTP, Gmail o SendingBlue"
tags:
  - correo
  - plantillas
  - plataforma
---

# Plantillas de correo del sistema y envío unificado por SMTP, Gmail o SendingBlue

## Resumen

Nuevo administrador de plantillas en Plataforma > Plantillas de Correo, configuración por caso (activo, motor, copia) en Editar Configuracion y un envío único para SMTP, Gmail y SendingBlue. Se corrigieron los fallos de Gmail y SendingBlue.

## Descripción

### Contexto

Cada módulo armaba su correo y lo enviaba por `ControllerBase::Base_*Mail`; Gmail no entregaba y SendingBlue siempre informaba éxito.

### Porqué

Poder editar los correos del sistema sin tocar código, elegir el motor por caso y saber si un envío falló.

### Descripción

Se creó `MailTemplateService` con transportes por motor, el módulo de plantillas con catálogo fijo y override en `core_plantillas_correo`, y se migraron recuperación de contraseña, avisos de reservas y la página de pruebas. Se eliminaron `Base_*Mail` de `ControllerBase` y `admin/app/templates/Mail/`.

## Contenido del cambio

Casos: recuperación de contraseña, reserva creada, reserva actualizada y correo de prueba. Cada caso (salvo la prueba) tiene interruptor, motor propio y copia. Un fallo de envío ya no pasa en silencio: queda en el log del servidor y la recuperación de contraseña invalida el enlace.

## Notas

Para enviar por Gmail hay que cargar en `.env` una contraseña de aplicación; para SendingBlue, api-key y remitente verificado. Los sitios `sites_*` conservan su propio envío. En bases existentes hay que crear la tabla `core_plantillas_correo` (DDL en `install.sql`).
