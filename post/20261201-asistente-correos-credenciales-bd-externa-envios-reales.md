---
title: "Asistente Correos: credenciales, BD externa y activación segura de envíos reales"
tags:
  - asistente-correos
  - backoffice
  - seguridad
---

# Asistente Correos: credenciales, BD externa y activación segura de envíos reales

## Resumen

La ficha de la automatización ya permite guardar y probar las credenciales del cliente, descubrir su base de datos y aprobar las consultas, y exige una prueba de correo reciente y una confirmación escrita antes de enviar correos reales.

## Descripción

### Contexto

Las pestañas Correo y Credenciales de la ficha tenían reservado su lugar, pero faltaban las pantallas de credenciales y de la conexión directa a la base de datos del cliente, y pasar de modo prueba a envíos reales no pedía ninguna comprobación.

### Porqué

Un asistente que envía correos a terceros no debe activarse por descuido, y las credenciales (SMTP, sistema externo, base de datos, IA, Google y Microsoft) no deben verse ni siquiera por quien administra las automatizaciones, salvo que tenga el permiso propio de Credenciales.

### Descripción

Con el permiso *Asistente - Credenciales* se ve el estado de cada tipo, se editan los valores (un secreto vacío conserva el guardado), se prueban con lo guardado y se borran. Los secretos se guardan cifrados y nunca se vuelven a mostrar; los servidores y las URL deben ser públicos. La prueba del correo envía un mensaje real a un destino indicado y deja constancia de su fecha. En la conexión directa, la plataforma lee solo la estructura de la base de datos del cliente, la IA propone tres consultas de lectura y quedan pendientes hasta que alguien las revisa y las aprueba; una consulta se rechaza si no es un SELECT simple sobre las tablas descubiertas o si el esquema cambió. Para apagar el modo prueba de una automatización hay que haber probado el correo en las últimas 24 horas y escribir ENVIAR; volver al modo prueba no exige nada. Además, las acciones sobre una casilla (ver, editar, borrar, probar, carpetas y enlace) ahora comprueban que la casilla pertenece a la automatización desde la que se abre.

## Contenido del cambio

Quien administra puede dejar una automatización lista de punta a punta (operación, casillas, credenciales y consultas a la base de datos) con los resguardos para no enviar correos reales por error ni acceder a casillas ajenas.

## Notas

Sin breaking changes. Las peticiones de ver, editar y borrar una casilla ahora llevan la automatización de origen: la ficha ya las envía. Queda pendiente probar el envío real de correo y la conexión a una base de datos externa en un entorno con red.
