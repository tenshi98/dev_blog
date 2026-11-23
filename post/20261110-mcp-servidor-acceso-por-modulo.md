---
title: "MCP servidor: acceso por módulo y usuarios con nombre"
tags:
  - mcp
  - seguridad
  - sdd
---

# MCP servidor: acceso por módulo y usuarios con nombre

## Resumen

El servidor MCP deja de exigir un permiso propietario por tabla: cualquier permiso de un módulo da acceso a todas sus tablas expuestas. Las tablas de entidades y solicitantes pasan a ser consultables sin contraseña ni datos del representante legal, y los registros muestran el nombre del usuario junto a las columnas `idUsuario*`.

## Descripción

### Contexto

La regla de permiso propietario (D-11) dejaba fuera unas 30 tablas principales y su ampliación (ADR-0014) la complicaba más. Las tablas con columna de contraseña se ocultaban enteras.

### Porqué

El usuario pidió mostrar las tablas que declara el instalador salvo las sensibles, de modo que quien tenga acceso a un módulo vea sus tablas, mostrando de los usuarios solo el nombre.

### Descripción

Se actualizan requisitos, specs, arquitectura, validación y el árbol de tasks del proyecto `mcp-servidor`; se crea el ADR-0015 que sustituye al 0014; se cancelan 5 tasks y se añaden 21 nuevas. No se ha implementado código.

## Contenido del cambio

- Acceso por módulo (cualquier controlador del módulo en el alcance del token); el manifiesto `mcp.php` solo puede restringir.
- Se ocultan columnas de contraseña, no tablas; `entidades_listado` y `solicitantes_listado` muestran contacto y datos de red, nunca `password*` ni `RepLegal*`.
- Lista `HIDDEN_TABLES` para enlaces y cuentas de terceros; `core_*` ya no se oculta por prefijo salvo `core_permisos_*`.
- `<columna>_nombre` junto a `idUsuario`, `idUsuarioEdicion`, `idUsuarioCreador` e `idUsuarioResponsable`, con una consulta por página y `GRANT` por columnas.

- Confirmado por el usuario: solo `Nombre`; 5 tablas de enlace visibles; estado `cancelada` local. Cambio: sin el `GRANT` (o si falla la consulta) el MCP degrada, registros sin `<columna>_nombre` y `error_log`, sin `-32603`.

## Notas

Acción requerida del operador al implementarse: `GRANT SELECT (idUsuario, Nombre) ON usuarios_listado` para la cuenta `MySQL_MCP` y regenerar la caché del catálogo. Sin el `GRANT` el MCP sigue funcionando sin nombres de usuario. Sin breaking changes para los módulos.
