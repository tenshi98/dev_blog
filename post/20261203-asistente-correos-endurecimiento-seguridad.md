---
title: "Asistente de correos: endurecimiento de seguridad y cierre del proyecto"
tags:
  - asistente-correos
  - seguridad
---

# Asistente de correos: endurecimiento de seguridad y cierre del proyecto

## Resumen

Se corrigen los hallazgos de la auditoría de seguridad del asistente y se cierra el proyecto, dejando pendientes el ciclo real de ingesta y la retirada del sistema de origen.

## Descripción

### Contexto

La auditoría final y las revisiones por rebanada dejaron varios hallazgos abiertos en la sesión, el login, las respuestas por correo y el acceso a bases de datos externas.

### Porqué

Cerrar los riesgos antes de dar el proyecto por terminado.

### Descripción

- La sesión ahora también expira por inactividad cuando se reabre con la cookie de sesión.
- El registro de intentos de acceso fallidos ya no guarda la contraseña escrita, y el mensaje de bloqueo indica la duración real.
- Los errores de seguridad de formulario (419) se devuelven con su código HTTP real, lo que permite el reintento automático.
- Responder una duda por correo exige que no haya vencido el plazo, usa un código más largo y se descarta si el correo falla la verificación SPF/DKIM/DMARC cuando esa información existe.
- Las consultas SQL propuestas para la base de datos del cliente solo pueden usar un conjunto cerrado de funciones.
- La purga de adjuntos comprueba la ruta antes de borrar, y la conexión a la base de datos del cliente intenta cifrar por defecto.
- Se quitaron usos de PDO que el ADR del módulo no permite.

Detalle técnico: `docs/history/2026-12-03_asistente-correos-endurecimiento-y-cierre--developer.md`.
