---
title: "Asistente IA v2: plan técnico y tareas listas"
tags:
  - asistente-ia
  - planificacion
  - modelos-locales
---

# Asistente IA v2: plan técnico y tareas listas

## Resumen

Se preparó la especificación completa de la segunda versión del Asistente IA: más funciones en Conversaciones, Skills y Traductor, siete pantallas nuevas y modelos de IA alojados en el propio servidor. Aún no se programó nada.

## Descripción

### Contexto

El Asistente IA ejecuta sus modelos en el navegador y los descarga de servicios de terceros. Su código está dentro de las vistas, lo que dificulta ampliarlo.

### Porqué

Se quiere ampliar el asistente, no depender de terceros y mantener los modelos fuera de las carpetas públicas e internas del software.

### Descripción

Se creó el proyecto `projects/asistente_ia_v2/` con requisitos, especificaciones, arquitectura, validación y 367 tareas atómicas repartidas en cinco fases, y dos decisiones de arquitectura propuestas (modelos locales y copiloto local). Quedan ocho decisiones que debe tomar el usuario antes de empezar.

## Contenido del cambio

El plan cubre resumen y acta de conversaciones, exportar subtítulos, traducción en sesión, varios hablantes, audio subido, sentimiento y entidades, un copiloto local, y nuevas pantallas de transcripción de archivos, actas, análisis de texto, OCR, catálogo de modelos, informe de uso y widgets.

## Notas

Sin breaking changes ni acción requerida por ahora. Requiere responder las decisiones abiertas (ruta de la carpeta de modelos, espacio en disco, licencias y otras) para desbloquear la implementación.
