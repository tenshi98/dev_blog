---
title: "Generar actas con IA desde Actas y minutas"
tags:
  - asistenteIA
  - actas
---

# Generar actas con IA desde Actas y minutas

## Descripción

### Contexto

El mantenedor de actas y minutas solo guardaba texto escrito a mano. La IA que resume una conversación y redacta su acta estaba únicamente en la pantalla de Conversaciones.

### Porqué

Poder obtener un borrador de acta a partir de una conversación sin salir de Actas, y revisarlo antes de guardarlo.

### Detalle

- Los formularios de alta y edición tienen un botón «Generar con IA desde la conversación», que se activa al elegir una conversación propia.
- El texto generado rellena el contenido y se puede editar; no se guarda hasta pulsar Guardar. Si ya había texto, pide confirmación antes de reemplazarlo.
- No modifica el resumen ni el acta de la conversación.
- Requiere el copiloto remoto configurado; con el copiloto en modo local avisa de que no está disponible.
- La nueva ruta se activa al ejecutar «Actualizar Modulo». Aún no se ha probado contra un proveedor real ni en el navegador.
