---
title: "CRM fuera del alcance del MCP y de la consulta por IA"
tags:
  - crm
  - seguridad
---

# CRM fuera del alcance del MCP y de la consulta por IA

## Resumen

Los datos del CRM no se pueden consultar por el servidor MCP, por tokens de API ni por la consulta de base de datos con IA.

## Descripción

### Contexto

Esas herramientas descubren los módulos instalados de forma automática.

### Porqué

El CRM contiene datos personales de contactos y clientes potenciales.

### Descripción

Se excluyó el módulo y sus tablas en cada punto de entrada y se añadió una suite que lo comprueba.

## Contenido del cambio

Quien use el MCP o la consulta por IA no verá el CRM, ni siquiera manipulando la petición.

## Notas

Sin breaking changes ni acción requerida.
