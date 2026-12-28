---
title: "CRM: altas simultáneas y envío de campañas"
tags:
  - crm
---

# CRM: altas simultáneas y envío de campañas

## Resumen

Se corrigen dos fallos: las campañas no llegaban a los contactos y las altas hechas al mismo tiempo podían fallar.

## Descripción

### Contexto

Los fallos aparecieron en las pruebas de envío y de uso simultáneo, antes de usar el módulo con datos reales.

### Porqué

Una campaña dirigida a contactos no enviaba ningún correo, y dos personas creando registros a la vez podían recibir un error o el mismo responsable.

### Descripción

- Los correos de campaña a contactos ahora se envían, con el nombre de su cuenta.
- Un correo que no se puede preparar se reintenta un número limitado de veces y queda marcado con error.
- Las altas simultáneas de leads y casos funcionan y el reparto alterna responsables.

## Contenido del cambio

Dos correcciones y una prueba automática nueva.

## Notas

Las pruebas usaron un envío de correo simulado; falta probar con correo real y en navegador.
