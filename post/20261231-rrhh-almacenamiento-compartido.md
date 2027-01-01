---
title: "Archivos del portal de trabajadores en una carpeta privada compartida"
tags:
  - recursos-humanos
  - seguridad
---

# Archivos del portal de trabajadores en una carpeta privada compartida

## Resumen

La carpeta de los archivos sellados del portal ahora se puede configurar, para que portal y backoffice la compartan con usuarios distintos del mismo grupo o desde una carpeta de red.

## Descripción

### Contexto

Los archivos se guardaban dentro del proyecto con permisos que solo servían si ambos sitios ejecutaban PHP con el mismo usuario.

### Porqué

Permitir usuarios separados o almacenamiento en red.

### Descripción

Nueva variable `PORTAL_TRABAJADORES_STORAGE` en el `.env` del backoffice y del portal. Carpetas 2770 y archivos 0660. Se rechazan rutas relativas, inexistentes, dentro del proyecto o publicadas por el sitio.

## Contenido del cambio

Sin configurar, todo sigue en `sites_portal_trabajadores/storage`.

## Notas

Con usuarios PHP distintos hay que crear el grupo común y ajustar los permisos de lo ya guardado; si se cambia de carpeta, copiar los archivos existentes. Pasos en `INSTALLATION.md` §6.5.
