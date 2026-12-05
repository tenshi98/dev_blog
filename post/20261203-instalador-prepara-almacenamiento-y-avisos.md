---
title: "El instalador del asistente de correos prepara su almacenamiento y avisa si falla"
tags:
  - asistente-correos
  - instalador
  - almacenamiento
---

# El instalador del asistente de correos prepara su almacenamiento y avisa si falla

## Resumen

Al instalar el módulo se crea o verifica la carpeta privada `storage/`, se aplican permisos y, en una instalación nueva, se vacía lo que hubiera dentro. Si algo falla por permisos, la instalación continúa y se muestra un aviso.

## Descripción

### Contexto

El instalador solo creaba las carpetas. La pantalla de instalación ignoraba cualquier detalle de la respuesta.

### Porqué

Evitar que una instalación nueva herede archivos antiguos y que los problemas de permisos pasen desapercibidos sin impedir la instalación.

### Detalle

- Instalación nueva (el módulo no estaba instalado): `storage/` se vacía, quedando solo `.htaccess` y las carpetas `adjuntos`, `logs`, `outbox` y `tmp`. Reinstalar tras desinstalar cuenta como instalación nueva.
- «Actualizar módulo»: no borra nada.
- Carpetas con permisos 0750 y archivos 0640. No se siguen enlaces simbólicos y, si `storage/` es un enlace, no se vacía.
- Los avisos se registran en el log del servidor y se muestran como alerta amarilla tras instalar o actualizar.
