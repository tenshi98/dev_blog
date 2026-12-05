---
title: "Asistente de correos: controlador de Reglas globales"
tags:
  - asistente-correos
  - reglas
---

# Asistente de correos: controlador de Reglas globales

## Descripción

Se añade el controlador `asistenteCorreosReglas`, que permite listar, ver y editar las 7 reglas base del agente (solo la base global) y consultar y restaurar su historial.

Cada guardado conserva el contenido anterior como versión (las 50 últimas por regla) dentro de la misma transacción, y restaurar una versión guarda antes el contenido actual, de modo que nunca se pierde nada. El contenido se valida con el helper del módulo antes de guardar. La auditoría registra la regla y el tamaño, nunca el texto.

Las vistas correspondientes se entregan en tareas aparte.
