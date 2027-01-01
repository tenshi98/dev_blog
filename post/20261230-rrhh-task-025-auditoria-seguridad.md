---
title: "Recursos Humanos: auditoría de seguridad de la fase 1"
tags:
  - recursos-humanos
  - seguridad
---

# Recursos Humanos: auditoría de seguridad de la fase 1

## Resumen

Se auditó el módulo y el portal de trabajadores. No hubo hallazgos críticos; se corrigieron uno alto, dos medios y los bajos de código.

## Cambios que se notan

- **Todos los sitios:** los límites de intentos ahora duran lo declarado. Antes, una llamada con ventana corta borraba los de 15 minutos o 1 hora.
- **Todos los sitios:** los registros de errores de base de datos ya no guardan los valores (RUT, correos).
- **Portal de trabajadores:** pedir un código tarda al menos 4 segundos, exista o no la cuenta.
- **Portal de trabajadores:** la clave nueva no puede contener el RUT.

## Antes de desplegar

- Aplicar el GRANT nuevo; si el usuario ya existe, revocar antes sus permisos.
- Dar escritura a `storage/` del portal y configurar `PORTAL_BOX_PUBLIC`.

## Pendiente

Probar las pantallas en navegador y el envío real de correo.
