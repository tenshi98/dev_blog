---
title: "Corrección de seguridad en el perfil de usuario"
tags:
  - seguridad
---

# Corrección de seguridad en el perfil de usuario

## Resumen

Un usuario ya no puede actuar como otro, subir sus privilegios ni borrar archivos ajenos desde su perfil.

## Descripción

### Contexto

El perfil confiaba en datos enviados por el navegador.

### Porqué

Permitía tomar cuentas ajenas.

### Descripción

La identidad y el archivo a borrar salen del servidor. Cambiar la contraseña exige la actual. La contraseña cifrada deja de enviarse a la página.

## Contenido del cambio

Cambios en el perfil y en el borrado de archivos.

## Notas

Sin cambios en la base de datos. Pendiente de probar en navegador con sesión.
