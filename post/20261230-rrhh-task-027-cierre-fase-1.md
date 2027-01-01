---
title: "Recursos Humanos: cierre de la fase 1"
tags:
  - recursos-humanos
  - cierre
---

# Recursos Humanos: cierre de la fase 1

## Resumen

La fase 1 (Bienestar) quedó cerrada: fichas, préstamos, bonificaciones, liquidaciones, informes, correos y portal de trabajadores.

## Resultado de la revisión

- El módulo y los portales pasan sus pruebas.
- Instalar, actualizar, desinstalar y reinstalar funcionan en una base vacía.
- Se corrigieron formularios que no usaban los campos estándar de la plataforma.

## Pendiente antes de usar en producción

- Recorrer las pantallas en navegador y guardar cada formulario.
- Probar el envío real de correo y activar los crons.
- Aplicar el usuario MySQL del portal, dar escritura a sus carpetas y configurar su `.env`.

## Aviso

En Observaciones y Comprobante del egreso el teclado ya no admite algunos símbolos (por ejemplo `#`, `$`, `%`), como en el resto de campos de texto de la plataforma.
