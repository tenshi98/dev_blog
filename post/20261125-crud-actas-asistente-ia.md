---
title: "Actas y minutas en el Asistente IA"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Actas y minutas en el Asistente IA

## Resumen

El Asistente IA tiene ya el mantenedor de actas y minutas: crear, ver, editar, borrar y filtrar documentos de texto, ligados opcionalmente a una conversación o a una transcripción.

## Descripción

### Contexto

La tabla de actas existía pero faltaba la pantalla para gestionarlas. Esta entrega añade el listado y sus formularios siguiendo el patrón del resto de listados del módulo.

### Porqué

Permitir redactar y consultar actas y minutas de reuniones, y relacionarlas con las conversaciones o transcripciones propias, sin que nadie vea ni edite las de otras personas (salvo el nivel más alto).

### Detalle

- Nuevo permiso «Asistente IA - Actas y minutas» con sus rutas, que se activan al ejecutar «Actualizar Modulo».
- Listado con filtro por título, tipo, estado, conversación y transcripción, con carga incremental, y formularios de alta y edición.
- El contenido se guarda como texto plano de hasta 20000 caracteres; el tipo es acta o minuta.
- Las conversaciones y transcripciones que se pueden ligar son solo las del dueño del acta. Un vínculo ya elegido no se puede quitar desde el formulario.
- Incluye una suite de pruebas no destructivas. Aún no se ha probado contra una base de datos real ni en el navegador.
