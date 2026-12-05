---
title: "Asistente IA v2: desviaciones de informes y widgets aprobadas y huecos del copiloto local"
tags:
  - asistenteIA
  - asistente_ia_v2
---

# Asistente IA v2: desviaciones de informes y widgets aprobadas y huecos del copiloto local

## Descripción

### Contexto

Al implementar el Informe de uso y los widgets del módulo Asistente IA se tomaron cinco decisiones que la especificación no recogía, y el copiloto local dejó tres casos sin cubrir.

### Porqué

Documentar lo aprobado evita que la especificación contradiga el código, y las nuevas tareas dejan los huecos listos para implementarse.

### Detalle

- Informe de uso: el nivel «ver todos los usuarios» se lee del permiso de Conversaciones, se consulta cada una de las 5 tablas por separado y el filtro de fechas incluye todo el último día.
- Widgets: usan los nombres de permiso del instalador y se mantiene la protección de la carpeta.
- Copiloto local: se proponen 17 tareas para listar los modelos en Opciones con la marca «no instalado», volver al servidor remoto en modo automático si el dispositivo no carga el modelo, y elegir y rotular el modelo del resumen de Análisis.
- El informe de uso queda cerrado; los recuentos del proyecto se actualizan (478 tareas: 437 hechas y 41 pendientes).
