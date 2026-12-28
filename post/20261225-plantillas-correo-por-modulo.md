---
title: "Cada módulo lleva sus propias plantillas de correo"
tags:
  - plataforma
  - correo
  - modulos
---

# Cada módulo lleva sus propias plantillas de correo

## Resumen

Las plantillas de correo viajan ahora con el módulo que las usa. Un servidor que no tiene todos los módulos sigue enviando sin problemas los correos de los que sí tiene.

## Descripción

### Contexto

Todas las plantillas estaban en un único lugar de la plataforma, y el código que las procesa pertenecía a uno de los módulos opcionales.

### Porqué

Si ese módulo faltaba en producción, dejaban de salir todos los correos, incluido el de recuperación de contraseña.

### Descripción

Cada módulo guarda sus plantillas y la plataforma las reconoce al encontrar su carpeta. El procesamiento es ahora común. Las personalizaciones y la configuración existentes se conservan. Detalle en `docs/history/2026-12-25_plantillas-correo-por-modulo--developer.md`.

## Contenido del cambio

- La pantalla Plantillas de Correo indica a qué módulo pertenece cada una.
- Un botón envía una prueba de cada plantilla con datos de ejemplo.
- Un aviso muestra las plantillas personalizadas cuyo módulo no está en el servidor.
- Los ciudadanos reciben un correo cuando su solicitud se acepta o se rechaza.

## Notas

- Los dos avisos nuevos a ciudadanos quedan activos. Pueden desactivarse en Editar Configuración.
- Sin cambios de base de datos.
