---
title: "Asistente Correos: pestañas Operación y Correo"
tags:
  - asistente-correos
  - backoffice
  - correo
---

# Asistente Correos: pestañas Operación y Correo

## Resumen

La ficha de una automatización ya permite configurar la operación del agente y gestionar sus casillas de correo, con prueba de conexión, listado de carpetas y enlace de conexión para Gmail y Microsoft.

## Descripción

### Contexto

La ficha de la automatización tenía las pestañas reservadas, pero las pantallas de Operación y de Correo aún no existían.

### Porqué

Cada automatización necesita sus límites de funcionamiento (modo prueba, topes de preguntas y de gasto de IA, modelo, vigencia de enlaces y retención) y las casillas desde las que el agente lee los correos.

### Descripción

La pestaña Operación guarda 13 ajustes con sus rangos y deja constancia en la auditoría cuando una automatización pasa de modo prueba a envíos reales. En la pestaña Correo se crean, editan, ven y borran casillas de Gmail (API), IMAP con contraseña y Outlook/Microsoft 365. La contraseña se guarda cifrada y no vuelve a mostrarse; el servidor IMAP debe ser público. Cada casilla puede probarse, listar sus carpetas y, si es de Gmail o Microsoft, generar un enlace de conexión que vence a los 60 minutos y se usa una sola vez. Una casilla con mensajes no se borra: se desactiva.

## Contenido del cambio

Quien administra el asistente puede dejar lista una automatización: ajustar su operación y conectar sus casillas sin tocar la base de datos.

## Notas

Sin breaking changes. Quedan pendientes las exigencias para pasar a envíos reales (prueba SMTP reciente y confirmación escrita), que dependen de la pestaña Credenciales.
