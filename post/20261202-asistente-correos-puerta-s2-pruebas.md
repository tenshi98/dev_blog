---
title: "Asistente de correos: puerta S2 de pruebas cerrada"
tags:
  - asistente-correos
  - testing
  - seguridad
---

# Asistente de correos: puerta S2 de pruebas cerrada

## Resumen

Las 16 suites del módulo pasan (3392 casos, 0 fallos) tras 33 mutaciones del código y casos nuevos para SqlGuard, IDs cifrados y vistas. TASK-032.5 queda completada.

## Descripción

### Contexto

La puerta de revisión S2 se aprobó tras varias correcciones de SqlGuard, LinkSigner, `smtp_last_ok` e IDs cifrados.

### Porqué

Asegurar que las pruebas detectan regresiones de lo corregido y no solo que pasan.

### Descripción

Se mutó el código productivo (restaurado en cada caso), se detectaron 6 huecos de cobertura y se cerraron con casos en `testing/`. Evidencia por CLI en `projects/asistente-correos/validation/validation.md`.

## Contenido del cambio

Cada descifrado de id en los 5 controladores se comprueba contra `isValidDecrypted`, el formulario de Credenciales no puede volver a exponer la PK en claro y SqlGuard rechaza más variantes (barra invertida, `;` apilado, separadores raros, comentarios condicionales).

## Notas

Sin breaking changes ni acción requerida. Pendiente: recorrido manual en navegador y ciclo con Destinatarios (TASK-011).
