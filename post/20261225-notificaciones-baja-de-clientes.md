---
title: "Campañas de notificaciones: clientes que no quieren recibir mensajes"
tags:
  - campanas
  - whatsapp
---

# Campañas de notificaciones: clientes que no quieren recibir mensajes

## Resumen

Columna `idRecibeMensajes` en `entidades_listado`, con campo en el alta y la edición, y dato en la ficha.

## Descripción

### Contexto

No existía forma de marcar a un cliente que no quiere recibir mensajes.

### Porqué

El usuario pidió poder excluir a esos clientes de las campañas de notificaciones.

### Descripción

Columna `idRecibeMensajes` en `entidades_listado`, con campo en el alta y la edición, y dato en la ficha.

## Contenido del cambio

La marca solo afecta a las campañas de notificaciones; Partidas y cobranzas no la usan. El `.sql` se instala antes que el código.

## Notas

Instalar `20261225_01_entidades_recibe_mensajes.sql` antes de publicar el código.
