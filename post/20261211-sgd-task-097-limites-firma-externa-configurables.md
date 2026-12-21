---
title: "Límites de la firma externa configurables"
tags:
  - sistema-gestion-documental
  - firma
  - configuracion
---

# Límites de la firma externa configurables

## Resumen
La Configuración del módulo documental tiene una sección «Firma Externa» para ajustar los límites de la firma por enlace, con los valores actuales como defecto.

## Descripción
Se pueden configurar los fallos de firma antes de invalidar el enlace (5), los reenvíos por firmante (3) y por usuario (20) con su ventana (60 min), las visitas a la página de firma (30), los rechazos (5), los intentos de firma (5) y las peticiones por IP por minuto (40), con una ventana común de 15 minutos para visitas, rechazos e intentos. Todos admiten de 1 hasta un máximo (nunca se desactivan con 0) y, si falta el valor, se usa el defecto, por lo que el comportamiento no cambia mientras no se editen. Además, un error de servidor al firmar ya no cuenta como firma fallida: solo cuentan la clave o el certificado inválidos y la identificación que no coincide. Requiere reinstalar `documental` (`InstallModule`, idempotente) para añadir las 9 columnas. Detalle: `docs/history/2026-12-11_sgd-task-097-limites-firma-externa-configurables--developer.md`.
