---
title: "Documentación y verificación del portal ciudadano"
tags:
  - sistema-gestion-documental
  - portal-ciudadano
  - documentacion
---

# Documentación y verificación del portal ciudadano

## Resumen
El portal ciudadano queda documentado y probado de punta a punta; se corrigió que las cuentas creadas por la institución no se podían activar.

## Descripción

### Contexto
El portal público y su administración en el sistema interno estaban terminados, pero faltaba explicar cómo ponerlos en marcha y comprobar que funcionan juntos.

### Porqué
Quien instale el portal necesita los pasos, los permisos de base de datos y los límites; y era necesario asegurar que lo que envía el ciudadano llega protegido y el sistema interno puede aceptarlo.

### Descripción
Se agregaron las guías del módulo y del sitio (instalación, seguridad, configuración de la clave pública, licencias) y el inventario de módulos y sitios. Una prueba automática recorre el camino completo: la institución crea la cuenta, el ciudadano la activa, entra, envía una solicitud con un archivo, el sistema interno la abre y la acepta, y un rechazo se ve con su motivo. Esa prueba detectó que el código de activación que genera el sistema interno no era aceptado por el portal; ya está corregido.

## Contenido del cambio
Detalle en `docs/history/2026-12-16_sgd-task-087-portal-cierre--developer.md`. Verificado por CLI; no desde la UI de pruebas ni en navegador.
