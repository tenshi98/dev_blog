---
title: "Correcciones de seguridad y validación tras las pruebas adversariales"
tags:
  - seguridad
  - usuarios
  - instalador
---

# Correcciones de seguridad y validación tras las pruebas adversariales

## Resumen

Se corrigen defectos en el instalador, la configuración, el perfil y la gestión de usuarios detectados con pruebas adversariales.

## Descripción

### Contexto

Las pruebas adversariales de cada módulo registraron defectos de autorización, exposición de claves y validación.

### Porqué

Cerrar los defectos aprobados para corrección.

### Descripción

El instalador queda bloqueado en plataformas instaladas, las claves se muestran enmascaradas, la validación rechaza datos malformados y la cuenta superadministrador queda protegida en la gestión de usuarios.

## Contenido del cambio

Las pantallas de configuración ya no muestran las claves completas: dejar el campo vacío conserva la clave guardada y hay un interruptor para borrarla.

## Notas

El formulario de instalación responde 403 en una plataforma ya instalada. La protección de observaciones de superadministrador sigue pendiente.
