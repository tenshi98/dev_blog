---
title: Sistema de Gestión Documental: especificación completa y plan de trabajo
tags:
  - Gestión documental
  - Firma electrónica
  - Especificación
  - SDD
---

# Sistema de Gestión Documental: especificación completa y plan de trabajo

## Resumen

Queda definida la especificación del Sistema de Gestión Documental: requisitos, especificaciones, arquitectura, seis decisiones de arquitectura y un plan de 1228 tareas organizado en seis fases. Aún no se programó nada: el siguiente paso es aprobar la especificación.

## Descripción

### Contexto

El pliego de EPPEC pide un sistema documental propio, instalado en sus servidores, con redacción, firma electrónica, bandejas, búsqueda, respaldos y un portal para ciudadanos.

### Porqué

Antes de programar un desarrollo de este tamaño conviene fijar qué se construye, cómo encaja en la plataforma y qué queda fuera, para que cada pieza pueda revisarse y probarse por separado.

### Descripción

Se redactaron 122 requisitos vinculados a cada apartado del pliego, las especificaciones funcional, técnica, de datos, de rutas y de seguridad, la arquitectura y seis decisiones (exportación a PDF, firma propia, cifrado de archivos, auditoría, firma externa y portal ciudadano). El trabajo se divide en 1228 tareas pequeñas y verificables, con una prueba de concepto de firma antes de construir los flujos de firma.

## Contenido del cambio

El sistema tendrá cuatro módulos nuevos (organización, documental, firma electrónica y ciudadanos), una página pública para firmar por enlace y un sitio separado para los ciudadanos. Los archivos se guardarán cifrados, cada acción quedará registrada y las firmas se acumularán en el mismo PDF. Quedan fuera cargos temporales, directorios activos, roles configurables, la API real del Registro Civil y la integración con la herramienta corporativa de respaldo. Hay 14 preguntas abiertas que solo puede resolver el equipo de EPPEC.

## Notas

Sin breaking changes. Acción requerida: responder las dudas, aprobar los ADR 0035 a 0040 y la especificación antes de empezar la implementación. La primera tarea modifica código existente (renombre de la clase de exportación); también se añaden cuatro módulos y cuatro familias de tablas a las exclusiones del servidor MCP.
