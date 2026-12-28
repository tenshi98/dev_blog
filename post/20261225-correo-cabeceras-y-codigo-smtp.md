---
title: "Correo: cabeceras de baja y códigos de rechazo"
tags:
  - correo
  - crm
---

# Correo: cabeceras de baja y códigos de rechazo

## Resumen

Los motores de correo del sistema admiten cabeceras como `List-Unsubscribe` y ahora informan el código de rechazo del servidor.

## Descripción

### Contexto

El CRM va a enviar campañas con los mismos motores que el resto del sistema.

### Porqué

Una campaña debe ofrecer la baja desde el cliente de correo y distinguir una dirección inválida de un fallo pasajero.

### Descripción

Se añadió una lista cerrada de cabeceras opcionales y el código SMTP al resultado del envío.

## Contenido del cambio

Los correos existentes salen igual que antes.

## Notas

Sin breaking changes ni acción requerida.
