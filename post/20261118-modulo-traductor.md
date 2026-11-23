---
title: "Nuevo módulo Traductor: conversaciones traducidas en vivo con copiloto de IA configurable"
tags:
  - traductor
  - modulo
  - ia
  - sdd
---

# Nuevo módulo Traductor: conversaciones traducidas en vivo con copiloto de IA configurable

## Resumen

El backoffice incorpora un traductor de conversación en tiempo real: dos personas hablan en idiomas distintos y la pantalla transcribe, traduce y guarda cada turno. Un copiloto de IA opcional, configurable por el administrador, puede sugerir respuestas o armar fichas y resúmenes mientras se habla.

## Descripción

### Contexto

El proyecto de código abierto «Elffuss Translator» (Apache-2.0) funcionaba como página independiente, con las skills conectadas a un servicio externo fijo. El backoffice no tenía nada equivalente.

### Porqué

Se quería usar el traductor dentro de la plataforma, guardar las conversaciones y poder conectar la IA que cada organización prefiera, sin depender de un proveedor concreto ni modificar el diseño general del panel.

### Descripción

- Nuevo módulo `traductor` con listado de conversaciones (crear, ver, editar título, borrar) y un botón para abrir el traductor.
- La voz se reconoce y traduce en el propio navegador; el audio no sale del equipo. Cada turno traducido se guarda en el servidor, asociado al usuario.
- Cuatro skills en vivo (ventas, ficha de cliente, facilitador de reunión, resumen). La IA se configura en un único bloque al inicio del controlador (proveedor, dirección, modelo, clave, tiempo máximo y los textos de cada skill); sin configurar, el panel avisa en lugar de fallar.
- La clave nunca llega al navegador; hay límite de peticiones por usuario y registro de auditoría. La vista que propone la IA se muestra aislada y sin ejecutar scripts.
- Antes de empezar se pide aceptar un aviso: el texto se guarda y, con una skill activa, se envía al proveedor de IA.
- El módulo queda fuera del acceso por MCP y conserva el aviso de licencia Apache-2.0.

## Contenido del cambio

Conversaciones traducidas en vivo, historial por usuario y asistencia de IA opcional con el proveedor que se elija.

## Notas

- Acción requerida: ejecutar «Actualizar Modulo» en Sistema para crear tablas, permisos y rutas, y configurar el copiloto si se quiere usar.
- Requiere HTTPS o `localhost`, micrófono y, para la mejor experiencia, Chrome o Edge; la primera vez se descargan los modelos (una sola vez).
- Sin breaking changes. Informe/Excel de conversaciones no incluido.
