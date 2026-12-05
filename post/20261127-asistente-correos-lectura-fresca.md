---
title: "Asistente Correos: cifrado más fuerte y ajustes tras la revisión independiente"
tags:
  - Asistente Correos
  - Seguridad
---

# Asistente Correos: cifrado más fuerte y ajustes tras la revisión independiente

## Resumen
Tras una lectura independiente del plan, las credenciales se cifrarán con un método que además detecta manipulación, se corrigieron detalles del bloqueo de login y de los enlaces de un solo uso, y se fijaron los valores de alertas, logs e historial.

## Descripción

### Contexto
El plan usaba el cifrado general de la plataforma, que con la clave prevista solo ofrecía 64 bits efectivos y no detecta alteraciones.

### Porqué
Proteger mejor las credenciales de los clientes y evitar sorpresas operativas.

### Descripción
Se usa el cifrado autenticado de la librería sodium; un error de seguridad de página (419) ya no consume el enlace; el bloqueo de login cuenta los fallos en la ventana configurada; las alertas se repiten como máximo cada 48 h, el log rota a 10 MB con 10 archivos y se guardan 50 versiones de reglas y plantillas.

## Contenido del cambio
Mayor seguridad de credenciales y un plan más preciso.

## Notas
Sin breaking changes: aún no hay código. Cambiar la clave ENCODE_KEY_3 invalida las credenciales guardadas y los enlaces vivos; el README del módulo lo advertirá.
